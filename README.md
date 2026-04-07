# waldecorart

Verni staticka rekonstrukce webu `walldecorart.online` prevedena z lokalniho Wix mirroru bez redesignu.

## Co je tady hotove

- hlavni stranka a vsechny prevedene podstranky jako staticke routy
- lokalni mirrored assety ve slozce `static.wixstatic.com`
- napojeni na existujici Netlify projekt `walldecorart-online`

## Dulezite cesty

- homepage: `index.html`
- podstranky: `decor/`, `art/`, `metal/`, `scratched/`, `layers/`, `decor-1/`, `art-1/`, `kopie-art/`, `kopie-layers/`
- Netlify link: `.netlify/state.json`

## Lokalne

Jednoduche lokalni spusteni:

```bash
python3 -m http.server 4292 --directory .
```

Pak otevri:

`http://127.0.0.1:4292/`

## Netlify

Projekt je navazany na site ID:

`801dd97f-e6b9-4aa6-bca5-f9ddaf0a948c`

Produkce:

`https://walldecorart-online.netlify.app`

Nasazeni z teto slozky:

```bash
netlify deploy --prod --no-build --dir=.
```
