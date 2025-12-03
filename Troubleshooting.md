# 🔧 Troubleshooting

Guia de resolução de problemas comuns.

---

## 🛡️ pfSense

### VPN não conecta
```bash
# Verificar logs OpenVPN
Status > System Logs > OpenVPN

# Verificar RADIUS
Diagnostics > Authentication > Test RADIUS
```

**Causas comuns**:
- Credenciais incorretas
- FreeRADIUS não está a correr no DC
- Firewall a bloquear porta 1812

### Regra de firewall não funciona
1. Verificar ordem das regras (processadas de cima para baixo)
2. Verificar se alias está correto
3. Ver logs: Status > System Logs > Firewall

---

## 🖥️ Domain Controller

### LDAP não responde
```bash
# Testar Samba
sudo samba-tool domain info 192.168.1. 10

# Verificar serviço
sudo systemctl status samba-ad-dc

# Ver logs
sudo journalctl -u samba-ad-dc -f
```

### FreeRADIUS falha autenticação
```bash
# Testar localmente
radtest user password 127.0.0. 1 0 testing123

# Ver logs
sudo journalctl -u freeradius -f

# Testar LDAP bind
ldapsearch -x -H ldap://192. 168.1.10 -D "Administrator@fsociety. pt" -W -b "DC=fsociety,DC=pt"
```

---

## 📁 Nextcloud

### Utilizadores LDAP não aparecem
```bash
# Forçar sincronização
sudo -u www-data php /var/www/nextcloud/occ ldap:show-config
sudo -u www-data php /var/www/nextcloud/occ user:list
```

### Erro 504 Gateway Timeout
- Aumentar `proxy_read_timeout` no Nginx
- Verificar se PHP-FPM está a correr
- Ver logs: `/var/log/nginx/nextcloud-error.log`

---

## 🎫 Zammad

### WebSocket não conecta
```bash
# Verificar serviço
sudo systemctl status zammad-websocket

# Ver logs
sudo journalctl -u zammad-websocket -f
```

### Tickets não atualizam em tempo real
- Verificar proxy WebSocket no Nginx (/ws, /cable)
- Certificar que `proxy_http_version 1. 1` está configurado

---

## 🌐 Nginx / Webserver

### Certificado SSL inválido
```bash
# Renovar certificado
sudo certbot renew

# Verificar certificados
sudo certbot certificates

# Testar configuração
sudo nginx -t
```

### 502 Bad Gateway
- Backend não está a correr
- Verificar se IP/porta do upstream está correto
- Ver logs: `/var/log/nginx/error.log`

---

## 🛡️ CrowdSec

### Bouncer não bloqueia
```bash
# Verificar bouncers
sudo cscli bouncers list

# Verificar decisões
sudo cscli decisions list

# Ver métricas
sudo cscli metrics
```

### Falsos positivos
```bash
# Remover decisão
sudo cscli decisions delete --ip X.X.X. X

# Adicionar whitelist
sudo cscli parsers install crowdsecurity/whitelists
```

<div align="center">

<img src="https://raw.githubusercontent.com/RyanTech00/fsociety-infrastructure/main/docs/assets/images/fsociety-infrastructure.png" alt="FSociety Logo" width="200">

</div>