# Architecture

## Schéma général

Internet
│
▼
VPS DigitalOcean FRA1 (209.38.206.52)
├── Caddy (reverse proxy HTTPS)
│   ├── projet-cyber.duckdns.org → /var/www/portfolio
│   ├── grafana-projet-cyber.duckdns.org → localhost:3000
│   └── vault-projet-cyber.duckdns.org → localhost:8181
├── CrowdSec (IDS + bouncer iptables)
├── Prometheus + Node Exporter (monitoring)
├── Grafana (dashboard)
├── Vaultwarden (gestionnaire secrets)
├── Wazuh Agent → 10.0.0.2 (via WireGuard)
└── WireGuard (10.0.0.1)
│
│ Tunnel chiffré
│
VM Debian-Lab (192.168.14.131)
├── Wazuh Manager (SIEM)
├── OpenSearch (base de données logs)
├── Wazuh Dashboard (interface web)
└── WireGuard (10.0.0.2)

## Flux de sécurité

- Tout le trafic entrant passe par Caddy (HTTPS uniquement)
- CrowdSec analyse les logs et bannit les IPs malveillantes
- Les logs du VPS remontent au SIEM via le tunnel WireGuard chiffré
- Wazuh Manager corrèle les événements et génère des alertes
