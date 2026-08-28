# Online CV

Personal online CV and portfolio, served as a single-file static site at [cv.leonardomartz.com](https://cv.leonardomartz.com).

- `index.html` — self-contained HTML/CSS/vanilla JS, no build step, EN/ES language toggle
- `nginx.conf` / `docker-compose.yml` — Docker + nginx deployment behind a Cloudflare Tunnel

## Contact form

The contact form is protected by Cloudflare Turnstile and submits to a same-origin `/api/contact` endpoint backed by [cv-contact-relay](https://github.com/leonardomartz-dev/cv-contact-relay), a private, self-hosted relay that validates Turnstile server-side, queues submissions durably, and delivers them via Gmail and Telegram. That relay repo is private and reachable only over an internal Docker network — no public port is exposed.
