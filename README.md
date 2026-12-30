# SbancaBet Group

Pagina istituzionale temporanea.

## Pubblicazione GitHub Pages

- Repository: `sbancabetgroup-landing`
- Branch: `main`
- Cartella: `/ (root)`
- URL previsto: https://castaldoarcangelo88-source.github.io/sbancabetgroup-landing/

## Dominio personalizzato

Non aggiungere il file `CNAME` finché il DNS non è pronto: GitHub reindirizzerebbe l'URL `github.io` verso il dominio personalizzato.

Quando Antonio conferma l'attivazione, configurare:

- `sbancabetgroup.it` — record A: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- `www.sbancabetgroup.it` — record CNAME: `castaldoarcangelo88-source.github.io`
- In GitHub Pages impostare il dominio personalizzato `sbancabetgroup.it`
- Aggiungere il file `CNAME` con contenuto `sbancabetgroup.it`
- Attendere il certificato e attivare **Enforce HTTPS**

Non modificare i record MX/SPF/DKIM/DMARC della posta.

Nota: GitHub Pages non applica il file `_headers`; resta nel pacchetto per un eventuale passaggio a Cloudflare Pages/Netlify.
