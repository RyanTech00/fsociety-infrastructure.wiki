# ❓ FAQ - Perguntas Frequentes

---

## 🔧 Geral

### O que é o FSociety. pt?
É um projeto universitário que implementa uma infraestrutura empresarial completa, incluindo firewall, Active Directory, email, VPN e colaboração.

### Posso usar este projeto como base para o meu? 
Sim! O projeto está sob licença MIT.  Podes usar, modificar e distribuir. 

### Qual o custo desta infraestrutura? 
Todo o software utilizado é **open-source** e gratuito, inclusive o domínio, que foi registado em dominios.pt aproveitando da promoção de 1 ano de domínio .pt gratuito. O único custo real é o hardware (que não foi um custo, pois um dos integrantes do grupo tinha uma máquina parada em casa). 

---

## 🛡️ Segurança

### Porque usar Cloudflare?
- WAF gratuito com regras OWASP
- Proteção DDoS em todas as camadas
- CDN para performance
- SSL gratuito

### Porque CrowdSec em vez de Fail2Ban?
- Blocklist comunitária com ~70.000 IPs
- Suporte a múltiplos servidores
- Bouncers para Cloudflare, Nginx e firewall
- Dashboard centralizado

### Os serviços na DMZ acedem à LAN?
Apenas o estritamente necessário:
- DMZ → DC: LDAP (autenticação)
- DMZ → DC: DNS
- Tudo o resto é bloqueado

---

## 🔐 VPN

### Como funciona a autenticação VPN?
1. Cliente conecta ao OpenVPN
2.  pfSense envia credenciais ao FreeRADIUS
3. FreeRADIUS valida contra LDAP (Samba AD)
4. Grupo AD determina pool de IP
5. IP determina regras de firewall

### Posso usar VPN sem estar no AD?
Sim, existe um servidor VPN de backup (porta 1194) com autenticação local para emergências.

### Porque pools de IP por grupo? 
Para aplicar regras de firewall diferentes.  Ex:
- TI (10.8.0.10-59) → acesso total
- Comercial (10.8.0.160-209) → apenas DC e Internet

---

## 📧 Email

### Porque Mailcow? 
- Interface web moderna
- SOGo webmail integrado
- LDAP nativo
- Fácil gestão de domínios

### O email passa pelo Cloudflare? 
Não!  Os registos MX, SMTP e IMAP estão em modo "DNS-only" para evitar problemas de conectividade. 

---

## 📁 Ficheiros

### Porque Nextcloud em vez de OneDrive/Google Drive?
- Controlo total dos dados
- Integração LDAP nativa
- 65+ apps disponíveis
- Sem custos de licenciamento

### O Nextcloud está acessível externamente?
Sim, mas com restrições:
- Externos: apenas app Mail
- Internos/VPN: acesso completo

<div align="center">

<img src="https://raw.githubusercontent.com/RyanTech00/fsociety-infrastructure/main/docs/assets/images/fsociety-infrastructure.png" alt="FSociety Logo" width="200">

</div>