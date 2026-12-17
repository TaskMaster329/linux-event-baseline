# TLS certificates (self-signed)

Generated automatically by `scripts/ensure-tls-cert.sh` on install/start/update.

Files:
- `tls.crt` — certificate
- `tls.key` — private key (mode 0640)

To regenerate:

```bash
sudo rm -f /opt/leba/deploy/certs/tls.crt /opt/leba/deploy/certs/tls.key
sudo LEBA_PUBLIC_HOST=leba.example.local /opt/leba/scripts/ensure-tls-cert.sh
sudo systemctl restart leba
```

Do not commit real key material.
