# sclebal.com

Sitio personal mínimo: HTML estático en `public/`, desplegado como
Cloudflare Worker con static assets. Sin build.

## Despliegue desde GitHub (Workers Builds)

1. Sube esta carpeta a un repo de GitHub (la raíz del repo debe contener
   `wrangler.jsonc` y `public/`).
2. En Cloudflare: **Workers & Pages → Create application → GitHub**.
   Autoriza la app de Cloudflare en GitHub y elige el repo.
3. Build command: vacío (no hay nada que compilar).
   Deploy command: `npx wrangler deploy` (el de por defecto).
4. **Save and Deploy**. A partir de ahí, cada push a `main` despliega solo
   y cada rama genera una Preview URL.
5. El dominio `sclebal.com` va declarado como custom domain en
   `wrangler.jsonc`, así que el despliegue lo conecta solo una vez el
   dominio esté registrado en la misma cuenta de Cloudflare.

## Experimentos

Cada experimento vive en su propio subdominio plano
(`nombre.sclebal.com`) con su propio repo y despliegue. Nada de lab.
Por ahora no se sube ninguno.
