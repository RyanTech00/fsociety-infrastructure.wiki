# 🚀 Quick Start

Guia rápido para explorar a infraestrutura FSociety.pt. 

---

## 📋 Pré-requisitos

Para replicar esta infraestrutura, precisas de:

| Componente | Requisito Mínimo |
|------------|------------------|
| **Hardware** | 16 GB RAM, 256 GB SSD, CPU 4+ cores |
| **Hypervisor** | Proxmox VE 8.x |
| **Rede** | IP público, router com port forwarding |
| **Domínio** | Domínio registado (ex: fsociety.pt) |

---

## 🏗️ Ordem de Implementação

A infraestrutura deve ser implementada nesta ordem:

### Fase 1: Base
1. ✅ Instalar **Proxmox VE** no hardware
2. ✅ Criar VMs para cada servidor
3. ✅ Instalar **pfSense** como firewall

### Fase 2: Identidade
4. ✅ Configurar **Samba AD DC** (DNS + DHCP)
5. ✅ Criar utilizadores e grupos no AD
6. ✅ Configurar **FreeRADIUS** com LDAP

### Fase 3: Serviços LAN
7. ✅ Instalar **Nextcloud** com integração LDAP
8. ✅ Instalar **Zammad** para tickets
9. ✅ Configurar **Proxmox Backup Server**

### Fase 4: Serviços DMZ
10. ✅ Instalar **Mailcow** (email)
11. ✅ Configurar **Nginx** reverse proxy
12. ✅ Configurar **Proxmox Mail Gateway**

### Fase 5: Segurança
13.  ✅ Configurar **Cloudflare** (DNS + WAF)
14. ✅ Instalar **CrowdSec** em todos os servidores
15. ✅ Configurar **OpenVPN** com RADIUS

---

## 🔗 Links para Documentação

| Componente | Documentação |
|------------|--------------|
| pfSense | [docs/03-pfsense/](https://github.com/RyanTech00/fsociety-infrastructure/tree/main/docs/03-pfsense) |
| Domain Controller | [docs/04-domain-controller/](https://github.com/RyanTech00/fsociety-infrastructure/tree/main/docs/04-domain-controller) |
| Servidor Ficheiros | [docs/05-servidor-ficheiros/](https://github.com/RyanTech00/fsociety-infrastructure/tree/main/docs/05-servidor-ficheiros) |
| Webserver | [docs/06-webserver/](https://github.com/RyanTech00/fsociety-infrastructure/tree/main/docs/06-webserver) |

---

## ⚡ Dicas

> 💡 **Dica**: Começa sempre pelo pfSense e Domain Controller antes de qualquer outro serviço. 

> ⚠️ **Atenção**: Configura o DNS interno antes de adicionar servidores à DMZ.

> 🔐 **Segurança**: Instala CrowdSec em cada servidor logo após a instalação do OS. 


<div align="center">

<img src="https://raw.githubusercontent.com/RyanTech00/fsociety-infrastructure/main/docs/assets/images/fsociety-infrastructure.png" alt="FSociety Logo" width="200">


*"Control is an illusion, and whoever has the illusion has the control!"*

</div>