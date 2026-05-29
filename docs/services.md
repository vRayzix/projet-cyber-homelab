# Services

## VPS — Debian-SecureBox (209.38.206.52)

| Service | Port | Description |
|---|---|---|
| SSH | 2222/tcp | Accès admin, clés only |
| WireGuard | 51820/udp | Tunnel VPN vers Debian-Lab |
| Caddy | 80/443 | Reverse proxy HTTPS |
| Node Exporter | 9100 | Métriques système |
| Prometheus | 9090 | Collecte métriques |
| Grafana | 3000 | Dashboard supervision |
| Vaultwarden | 8181 | Gestionnaire secrets |
| Wazuh Agent | — | Remonte logs vers SIEM |
| CrowdSec | — | IDS + bouncer iptables |

## VM — Debian-Lab (192.168.14.131)

| Service | Port | Description |
|---|---|---|
| SSH | 22 | Accès local |
| WireGuard | — | Tunnel VPN vers VPS |
| Wazuh Manager | 55000 | SIEM — reçoit les agents |
| OpenSearch | 9200 | Base de données logs |
| Wazuh Dashboard | 443 | Interface web SIEM |
