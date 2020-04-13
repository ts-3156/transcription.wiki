CentOS 7

```
curl https://dl.eff.org/certbot-auto -o /usr/bin/certbot-auto
chmod 700 /usr/bin/certbot-auto

certbot-auto certonly --webroot -w /var/transcription/public -d [domain] --email [email] --debug
```