# Journal des décisions

Chaque choix structurant du projet, avec sa raison. Les commentaires du code renvoient à ces numéros.

| N° | Décision | Raison |
|---|---|---|
| 1 | Une VM par rôle, un bastion | Isoler les pannes ; une seule porte d'administration à protéger et à tracer |
| 2 | Terraform et un modèle cloud-init | VM identiques, recréables en une commande |
| 3 | Modèle sans swap | Permettre l'agrandissement du disque par cloud-init |
| 4 | VM backup protégée (`protection = true`), hors de `make rebuild` | Ne jamais détruire ce qui sert à reconstruire |
| 5 | CA interne plutôt que Let's Encrypt | Le domaine `lab.internal` n'est pas public : Let's Encrypt ne peut pas le vérifier |
| 6 | Certificat auto-signé de l'API Proxmox accepté (`insecure = true`) | La plateforme de l'école ne fournit pas de certificat signé ; la connexion reste interne à l'école et authentifiée par jeton |
| 7 | Garage plutôt que MinIO | API S3 standard, léger, activement maintenu |
| 8 | Déploiement manuel depuis la VM admin, pas de runner auto-hébergé | Un runner ouvrirait une porte d'entrée vers l'infrastructure |
| 9 | Tailscale sur la VM admin | Accès depuis l'extérieur sans port ouvert ni route vers le VLAN 19 |
| 10 | Codes 0 et 2 de cloud-init acceptés | Avertissement de syntaxe généré par Proxmox, sans erreur |
| 11 | Réseau Docker d'obs en 10.89.0.0/24 | Autoriser node_exporter sans ouvrir une plage trop large |
| 12 | Authentification de l'API dans Traefik | Aucune modification du code, secret dans le coffre |
| 13 | Filtrage DOCKER-USER sur le port d'origine | Seul moyen de filtrer les ports publiés par Docker |
| 14 | Correctifs Debian à la construction de l'image | Ne pas attendre la reconstruction de l'image officielle |
| 15 | Classement par règles plutôt que par IA | Décisions explicables et testées ; rien n'est perdu |
| 16 | Migrations idempotentes appliquées par Ansible | Faire évoluer la base sans la recréer, dans le bon ordre |
| 17 | Tests obligatoires avant la publication de l'image | Une régression du classement n'atteint pas la production |
| 18 | État Terraform local et copie chiffrée | Éviter la dépendance circulaire avec Garage |
| 19 | Point d'entrée doublé : edge et edge2, adresse virtuelle par keepalived (VRRP) | Service le plus critique, sans état : deux copies suffisent ; bascule automatique au lieu d'une reconstruction |
| 20 | Réseaux de l'école dans le coffre Ansible Vault | Ne pas publier les adresses de l'école sans casser le pare-feu |
| 21 | DNS des VM (1.1.1.1, 8.8.8.8) géré par Ansible | Le réseau de l'école bloque Quad9 depuis le 01/12/2026 ; corriger toutes les VM sans les recréer |
