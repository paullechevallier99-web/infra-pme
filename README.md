# infra-pme

![CI](https://github.com/paullechevallier99-web/infra-pme/actions/workflows/ci.yml/badge.svg)

Infrastructure d'hébergement d'un cabinet d'expertise comptable, **entièrement décrite par le code** :
gestionnaire de mots de passe, application de classement des factures, supervision avec alertes,
sauvegardes chiffrées, restauration testée chaque semaine, et point d'entrée HTTPS doublé
avec bascule automatique.

Projet réalisé pour l'épreuve E6 du BTS SIO, option SISR, sur la plateforme Proxmox de l'école.

## Résultats mesurés

| Mesure | Objectif | Résultat |
|---|---|---|
| Remise en service après la perte totale de la VM apps (RTO) | 1 h | **6 min 06 s** |
| Détection d'une panne (alerte Discord) | 5 min | **moins de 3 min 30 s** |
| Perte de données maximale (RPO) | 24 h | Sauvegarde chaque nuit, test de restauration chaque semaine |
| Panne du point d'entrée (Traefik arrêté sur edge) | Pas de coupure durable | **Bascule automatique** : edge2 reprend l'adresse virtuelle, les sites restent accessibles |
| Reconstruction | Depuis ce dépôt | Les 5 VM recréées par Terraform, configurées par Ansible |
| Images vulnérables bloquées par la CI avant la production | — | 3 (faille système, puis deux failles de bibliothèques, dont pypdf en décembre 2026) |

Le détail de l'exercice de reprise est dans [`docs/postmortems/2026-11-09-exercice-pra.md`](docs/postmortems/2026-11-09-exercice-pra.md).

## Contexte

Le cabinet Anonyme Expertise (contexte fictif : 25 salariés, 300 clients) n'a pas d'équipe informatique.
Ses mots de passe circulaient dans un tableur, ses factures étaient classées à la main, ses pannes
découvertes par les utilisateurs, et ses sauvegardes n'avaient jamais été testées.

| Besoin | Réponse |
|---|---|
| Gestionnaire de mots de passe en HTTPS | Vaultwarden derrière Traefik |
| Dépôt et classement des factures | API et worker : extraction du SIRET, de la date et du montant, bibliothèque web |
| Être prévenu d'une panne | Prometheus et Alertmanager, alertes sur Discord |
| Consulter les journaux | Loki et Grafana Alloy |
| Isoler les services | Une VM par rôle |
| Garder l'accès aux services si le point d'entrée tombe | Deux Traefik (edge, edge2) derrière une adresse IP virtuelle, keepalived (VRRP) |
| Ne pas dépendre d'une seule personne | Tout est dans ce dépôt, documenté |

## Architecture

```
                                                         ┌─ edge    172.31.19.2  Traefik principal  ┐ adresse virtuelle
Postes de l'école ─┐                                     ├─ edge2   172.31.19.6  Traefik de secours ┘ 172.31.19.10 (VRRP)
                   ├─ SSH ─ admin (bastion) 172.31.19.1 ─┼─ apps    172.31.19.3  Vaultwarden, factures, PostgreSQL, Redis
Tailscale ─────────┘                                     ├─ obs     172.31.19.4  Prometheus, Alertmanager, Grafana, Loki
                                                         └─ backup  172.31.19.5  Garage (S3) : sauvegardes restic
```

Les sites (`vault`, `factures`, `grafana.lab.internal`) pointent vers l'adresse virtuelle **172.31.19.10**,
jamais vers une VM précise.

| VM | Rôle | Créée par |
|---|---|---|
| admin | Bastion : Git, Terraform, Ansible. Seul point d'entrée de l'administration | À la main, documentée |
| edge | Point d'entrée HTTPS principal (Traefik), porte l'adresse virtuelle | Terraform |
| edge2 | Point d'entrée de secours (même Traefik), reprend l'adresse virtuelle si edge tombe | Terraform |
| apps | Vaultwarden, application factures, PostgreSQL, Redis, sauvegardes | Terraform |
| obs | Supervision : métriques, alertes, tableaux de bord, journaux | Terraform |
| backup | Stockage des sauvegardes, protégé contre la suppression | Terraform |

Sur chaque VM : node_exporter, cAdvisor et Grafana Alloy. Chaque flux réseau autorisé est décrit
dans une matrice, et appliqué par UFW et par la chaîne `DOCKER-USER`. Le DNS des VM
(1.1.1.1 et 8.8.8.8) est réglé par Ansible.

## Haute disponibilité du point d'entrée

edge et edge2 font tourner le même Traefik, avec les mêmes routes et le même certificat. keepalived
décide laquelle porte l'adresse virtuelle 172.31.19.10, avec le protocole VRRP :

- edge a la priorité **150**, edge2 la priorité **100** : en temps normal, edge porte l'adresse.
- Chaque VM teste son propre Traefik toutes les 2 secondes. Après 2 échecs, sa priorité baisse de 60 :
  edge passe à 90, sous edge2, qui prend l'adresse et l'annonce au réseau (ARP gratuit).
- Quand Traefik revient sur edge, sa priorité remonte à 150 et elle reprend l'adresse.
- Les messages VRRP ne sont acceptés par le pare-feu qu'entre edge et edge2.

Le rôle `keepalived` s'applique au groupe `edge` ; il a son test Molecule. Procédure de dépannage :
[`docs/runbooks/bascule-point-d-entree.md`](docs/runbooks/bascule-point-d-entree.md). Vérifier qui porte l'adresse :

```bash
for ip in 2 6; do ssh ops@172.31.19.$ip "hostname; ip -br a | grep 172.31.19.10"; done
```

## Démarrage

Prérequis : une VM admin avec Terraform, Ansible et Docker, un jeton d'API Proxmox, et le mot de passe
du coffre Ansible Vault dans `~/.ansible/vault_pass_homelab`.

```bash
cp terraform/ecole.auto.tfvars.example terraform/ecole.auto.tfvars   # valeurs de la plateforme
export PROXMOX_VE_API_TOKEN="$(cat ~/.proxmox_token)"
make up                  # crée les 5 VM
make deploy-initial      # configure tout, sauf les sauvegardes
# initialiser Garage : docs/runbooks/initialiser-garage.md
make deploy              # déploiement complet
```

| Commande | Effet |
|---|---|
| `make lint` | Vérifie les fichiers YAML, les rôles Ansible et la mise en forme Terraform |
| `make plan-deploy` | Montre ce que le déploiement changerait, sans rien modifier |
| `make deploy` | Déploie toute l'infrastructure |
| `make backup` · `make restore-test` | Lance une sauvegarde, ou un test de restauration |
| `make plan` · `make up` | Terraform : voir, puis appliquer les changements de VM |
| `make rebuild` | Détruit et recrée edge, edge2, apps et obs, puis les reconfigure (jamais backup) |
| `make test` | Tests Molecule des 9 rôles |
| `make help` | Liste de toutes les commandes |

## Structure du dépôt

| Dossier | Contenu |
|---|---|
| `terraform/` | Création des VM sur Proxmox (fournisseur bpg/proxmox, cloud-init) |
| `ansible/` | 9 rôles : `common`, `docker`, `agents`, `edge`, `keepalived`, `apps`, `garage`, `backup`, `observability` ; inventaire ; secrets chiffrés |
| `app/` | Application factures : API, worker, migrations de la base, tests |
| `pki/` | Autorité de certification interne (clés privées chiffrées) |
| `docs/` | Runbooks, post-mortem, journal des décisions ([`decisions.md`](docs/decisions.md)) |
| `.github/workflows/` | Intégration continue |

## Sécurité

- **Aucun secret en clair** : mots de passe, jetons et clés privées sont chiffrés avec Ansible Vault (AES-256).
  L'historique complet a été vérifié avec gitleaks. Les adresses propres à l'école sont elles aussi dans le coffre.
- **SSH par clé uniquement**, root refusé, administration depuis le seul bastion.
- **Pare-feu sur chaque VM**, entrant refusé par défaut, y compris pour les ports publiés par Docker (`DOCKER-USER`).
  VRRP n'est autorisé qu'entre edge et edge2.
- **HTTPS partout**, certificat signé par une autorité interne ; l'API exige un mot de passe et limite le débit.
- **Chaîne logicielle** : versions épinglées, mises à jour proposées par Renovate, scan Trivy bloquant
  avant toute publication d'image.

## Intégration continue

À chaque push : analyse des fichiers YAML et des rôles Ansible, vérification des règles d'alerte et de la mise
en forme Terraform, analyse du Dockerfile, tests de l'application, construction de l'image, scan de vulnérabilités,
puis publication sur GitHub Container Registry. Le déploiement reste une décision humaine, depuis le bastion.

## Sauvegardes et reprise

Chaque nuit, la VM apps sauvegarde la base PostgreSQL, Vaultwarden et les factures avec restic, chiffrées et
dédupliquées, vers Garage sur la VM backup. Chaque dimanche, un test restaure automatiquement la dernière
sauvegarde dans un environnement jetable et vérifie son contenu. Une alerte se déclenche si la dernière
sauvegarde réussie a plus de 26 heures.

Procédure de restauration : [`docs/runbooks/restauration.md`](docs/runbooks/restauration.md).

## Limites connues et suite

- **Pas de copie des sauvegardes hors de la plateforme** : une panne de Proxmox emporterait données et sauvegardes.
  Prochaine étape : `restic copy` vers un stockage externe (règle 3-2-1).
- **Haute disponibilité partielle** : seul le point d'entrée est doublé. apps (PostgreSQL, Vaultwarden) reste
  unique, et toutes les VM tournent sur le même nœud Proxmox, hors de mon contrôle.
  Prochaine étape : réplication de PostgreSQL, puis Vaultwarden en actif-passif.
- **Le groupe Ansible `edge` porte le nom d'une VM** : `hosts: edge` ne viserait que la VM edge, donc `site.yml`
  cible `edge:edge2`. Prochaine étape : renommer le groupe.
- **Dépendance au réseau de l'école** : il filtre certains DNS (Quad9 bloqué depuis le 01/12/2026). Les VM
  utilisent 1.1.1.1 et 8.8.8.8, réglés par Ansible.
- La VM admin est configurée à la main, et le mot de passe du coffre y est stocké dans un fichier.
- Le classement ne lit pas les factures scannées (pas d'OCR) ; elles attendent une vérification manuelle.

## Tester l'application en local

Prérequis : Docker et le plugin Compose.

```bash
cd app
docker compose -f compose.dev.yml up -d --build
curl http://localhost:8000/healthz
```
