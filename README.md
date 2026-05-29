# Projet-Cyber Homelab

Infrastructure sécurisée personnelle montée dans le cadre de ma recherche d'alternance en cybersécurité (BUT R&T, IUT de Colmar).

## Stack

| Service | Rôle | Status |
|---|---|---|
| Caddy | Reverse proxy + HTTPS auto | ✅ |
| WireGuard | Tunnel chiffré VPS ↔ VM | ✅ |
| Prometheus + Grafana | Supervision temps réel | ✅ |
| Wazuh SIEM | Détection d'intrusion | ✅ |
| CrowdSec | IDS + bouncer iptables | ✅ |
| Vaultwarden | Gestionnaire de secrets self-hosted | ✅ |

## Architecture

- **VPS** : DigitalOcean FRA1 — Debian 12, 2vCPU/4Go RAM (Debian-SecureBox)
- **VM** : VMware Workstation — Debian 12, 4Go RAM (Debian-Lab)
- **Tunnel** : WireGuard 10.0.0.1 ↔ 10.0.0.2
- **Domaine** : projet-cyber.duckdns.org

## Services exposés

- https://projet-cyber.duckdns.org — Portfolio
- https://grafana-projet-cyber.duckdns.org — Grafana
- https://vault-projet-cyber.duckdns.org — Vaultwarden

## Compétences démontrées

- Hardening Linux (Lynis 68/100)
- VPN WireGuard manuel (sans Tailscale)
- SIEM Wazuh avec agents distants
- Reverse proxy Caddy + DNS-01 challenge
- IDS CrowdSec + bouncer iptables
- Monitoring Prometheus/Grafana

## Profil

BUT Réseaux & Télécommunications — IUT de Colmar  
Recherche alternance cybersécurité/sysadmin — septembre 2026  
[LinkedIn](https://linkedin.com/in/lucas-c-961610396)
