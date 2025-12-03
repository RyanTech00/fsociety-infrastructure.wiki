# 🏗️ Arquitetura

Visão detalhada da arquitetura de rede FSociety.pt. 

---

## 📊 Diagrama de Rede

<div align="center">
<img src="https://raw.githubusercontent.com/RyanTech00/fsociety-infrastructure/main/docs/assets/images/arquitetura-rede-fsociety.png" alt="Arquitetura FSociety" width="900">
</div>
---

## 🔒 Zonas de Segurança

### WAN - Internet (Não Confiável)
- **Rede**: 188.81.65.191 (IP Público)
- **Função**: Gateway para Internet
- **Proteção**: Cloudflare (WAF + DDoS)

### LAN - Rede Corporativa (Alta Confiança)
- **Rede**: 192.168.1.0/24
- **Gateway**: 192.168.1.1 (pfSense)
- **Servidores**:

| IP | Servidor | Serviços |
|----|----------|----------|
| .10 | Domain Controller | AD, DNS, DHCP, RADIUS, Kerberos |
| .30 | Proxmox Backup | PBS, backups |
| .40 | File Server | Nextcloud, Zammad |

### DMZ - Servidores Públicos (Média Confiança)
- **Rede**: 10.0.0.0/24
- **Gateway**: 10.0.0.1 (pfSense)
- **Servidores**:

| IP | Servidor | Serviços |
|----|----------|----------|
| .10 | Mail Gateway | PMG, anti-spam |
| .20 | Mail Server | Mailcow (Postfix, Dovecot, SOGo) |
| .30 | Web Server | Nginx reverse proxy |

### VPN - Utilizadores Remotos (Autenticada)
- **Rede**: 10.8.0.0/24 (RADIUS) + 10.9.0.0/24 (Local)
- **Gateway**: 10.8.0.1 / 10.9.0.1
- **Autenticação**: RADIUS → LDAP (Active Directory)

**Pools por Grupo AD**:
| Grupo | Pool IP | Acesso |
|-------|---------|--------|
| GRP_TI | 10.8.0.10-59 | Total |
| GRP_Gestores | 10.8.0.60-109 | LAN + DMZ + Internet |
| GRP_Financeiro | 10.8.0.110-159 | DC + Internet |
| GRP_Comercial | 10. 8.0.160-209 | DC + Internet |
| GRP_VPN_Users | 10.8.0.210-254 | Mail + Nextcloud |

---

## 🛡️ Camadas de Segurança

```
┌─────────────────────────────────────────────────┐
│  CAMADA 1: EDGE (Cloudflare)                    │
│  • WAF com OWASP Rules                          │
│  • Mitigação DDoS L3/L4/L7                      │
│  • CDN com 330+ datacenters                     │
│  • SSL/TLS Full (Strict)                        │
├─────────────────────────────────────────────────┤
│  CAMADA 2: PERÍMETRO (pfSense)                  │
│  • 72 regras de firewall                        │
│  • 34 aliases configurados                      │
│  • NAT e Port Forwarding                        │
│  • VPN com RADIUS/LDAP                          │
├─────────────────────────────────────────────────┤
│  CAMADA 3: HOST (CrowdSec)                      │
│  • 57+ cenários de deteção                      │
│  • 3 bouncers por servidor                      │
│  • Blocklist: ~70. 000 IPs                      │
│  • Análise de logs em tempo real                │
└─────────────────────────────────────────────────┘
```

---

## 🔄 Fluxos de Tráfego

### Acesso Externo (Internet → Serviços)
```
Internet → Cloudflare → pfSense (NAT) → DMZ → Serviço
```

### Acesso VPN (Remoto → LAN)
```
Cliente VPN → pfSense (OpenVPN) → RADIUS → AD → Pool IP → Regras Firewall
```

### Acesso Email (Cliente → Mailcow)
```
Cliente → Cloudflare (DNS-only) → pfSense (NAT) → Mailcow → LDAP Auth
```

<div align="center">

<img src="https://raw.githubusercontent.com/RyanTech00/fsociety-infrastructure/main/docs/assets/images/fsociety-infrastructure.png" alt="FSociety" width="200">

*"Control is an illusion, and whoever has the illusion has the control!"*

</div>