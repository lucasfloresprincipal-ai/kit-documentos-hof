# Kit Documentos para HOF — página de vendas

No ar em https://materiais.arcohof.com/kit-documentos-hof/

- A página fica em `site/` (`index.html` + `img/`).
- **Deploy automático:** o servidor (VPS srv2069599, pasta `/opt/kit-documentos-hof`) faz `git pull` a cada minuto
  (`/etc/cron.d/kit-documentos-hof`, log em `/var/log/kit-deploy.log`). Fez push na `main`, em até 1 minuto está no ar.
- Mudanças no `docker-compose.yml` não entram sozinhas: precisam de `docker compose up -d` no servidor.
