# Red Canyon Labs

Marketing website for Red Canyon Labs — a web development agency based in Southern Utah.

**Live:** https://redcanyonlabs.com

## Stack
- Static HTML/CSS/JS (no build step)
- Hosted on Hetzner VPS with Nginx
- SSL via Let's Encrypt
- Deployed via SCP

## Deploy
```bash
scp -i ~/.ssh/hetzner_openfinance index.html root@178.156.213.191:/var/www/redcanyonlabs/index.html
```

## Related
- [OpenFinance](https://openfinance.redcanyonlabs.com) — Open-source personal finance app
