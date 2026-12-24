# Bascule du point d'entrée (edge, edge2, keepalived)

**Quand l'utiliser :** l'adresse virtuelle 172.31.19.10 ne répond plus ; elle n'est portée par aucune des deux VM, ou par les deux ; edge ne la reprend pas à son retour ; ou pour tester la bascule.
**Impact :** si aucune VM ne porte l'adresse, plus aucun site n'est accessible (Vaultwarden, factures, Grafana). Si une seule edge fonctionne, les sites restent accessibles, mais il n'y a plus de secours.

## Rappel du fonctionnement

| VM | Adresse | Priorité VRRP | Rôle |
|---|---|---|---|
| edge | 172.31.19.2 | 150 | Porte l'adresse virtuelle en temps normal |
| edge2 | 172.31.19.6 | 100 | La reprend si edge tombe |

Chaque VM teste son Traefik toutes les 2 s (`curl https://127.0.0.1/`). Après 2 échecs, sa priorité baisse de 60. edge passe alors à 90, sous edge2, qui prend l'adresse. Au retour de Traefik, edge remonte à 150 et reprend l'adresse.

## 1. Constat : qui porte l'adresse ?

Depuis la VM admin :

    for ip in 2 6; do echo "== 172.31.19.$ip"; ssh -i ~/.ssh/homelab ops@172.31.19.$ip '
    hostname
    echo "keepalived : $(systemctl is-active keepalived)"
    sudo docker ps --format "{{.Names}}  {{.Status}}" | grep traefik || echo "traefik : ARRÊTÉ"
    echo "test local : $(curl -sk -o /dev/null --max-time 2 -w "%{http_code}" https://127.0.0.1/)"
    ip -br a | grep 172.31.19.10 || echo "adresse virtuelle : absente"
    sudo journalctl -u keepalived -n 6 --no-pager
    '; done

`test local : 404` est normal : Traefik répond, sans route pour l'adresse 127.0.0.1.

## 2. Diagnostic

| Constat | Cause | Résolution |
|---|---|---|
| L'adresse n'est sur **aucune** VM | keepalived arrêté sur les deux, ou les deux Traefik en panne | `sudo systemctl start keepalived` ; relancer Traefik : `cd /opt/edge && sudo docker compose up -d` |
| L'adresse est sur **les deux** VM (split-brain) | Les annonces VRRP ne passent pas entre elles | `sudo ufw status \| grep -i vrrp` sur chacune : chaque VM doit accepter l'autre. Sinon : `ansible-playbook playbooks/site.yml --limit edge:edge2` |
| `keepalived : inactive` sur une VM | Service arrêté, ou rôle jamais appliqué | `ansible-playbook playbooks/site.yml --limit edge:edge2` |
| edge ne reprend pas l'adresse alors que son Traefik répond | Les deux VM ont la même priorité : à priorité égale, VRRP ne reprend pas | `sudo grep priority /etc/keepalived/keepalived.conf` sur les deux (150 et 100 attendus) ; vérifier `keepalived_priority` dans `hosts.yml`, puis redéployer |
| Journal : `chk_traefik failed` | Traefik ne répond pas sur cette VM | `sudo docker logs --tail 30 edge-traefik-1`, puis [service-probe-failed.md](service-probe-failed.md) |
| L'adresse a basculé, mais les sites répondent en 504 | apps ou obs refusent edge2 | Vérifier `docker_user_allowed` dans `group_vars/apps.yml` et `obs.yml` (edge2 en source), puis redéployer apps et obs |

**L'état réel de keepalived** (priorité effective, état MASTER ou BACKUP), sans l'interrompre :

    sudo pkill -USR1 keepalived; sleep 1; sudo grep -E "State =|Effective priority" /tmp/keepalived.data

**Piège connu :** le groupe Ansible `edge` porte le nom d'une VM. `hosts: edge` ne vise que la VM edge : toujours cibler `edge:edge2`. Vérifier avec `ansible edge:edge2 --list-hosts` (2 VM attendues).

## 3. Tester la bascule

Terminal 1, sur la VM admin : une requête toutes les demi-secondes.

    while true; do printf "%s %s\n" "$(date +%T)" "$(curl -sk -o /dev/null --max-time 1 -w '%{http_code}' --resolve factures.lab.internal:443:172.31.19.10 https://factures.lab.internal/healthz)"; sleep 0.5; done

Terminal 2 : panne, puis retour.

    ssh -i ~/.ssh/homelab ops@172.31.19.2 "cd /opt/edge && sudo docker compose stop traefik"
    ssh -i ~/.ssh/homelab ops@172.31.19.2 "cd /opt/edge && sudo docker compose start traefik"

## 4. Vérification

- Terminal 1 : quelques `000` pendant la bascule, puis `200` en continu.
- Après la panne, l'adresse est sur edge2 (journal : `Entering MASTER STATE`).
- Après le retour, elle revient sur edge, et une seule VM la porte.
- Aucune alerte ServiceProbeFailed active.
