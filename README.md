<p align="center" data-brand-icon><picture><source media="(prefers-color-scheme: dark)" srcset="brand-kit/librus/icons/tile-dark.svg"><img src="brand-kit/librus/icons/tile-light.svg" alt="LIBRUS" width="96" height="96"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="brand-kit/doutrina/icons/tile-dark.svg"><img src="brand-kit/doutrina/icons/tile-light.svg" alt="DOUTRINA" width="96" height="96"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="brand-kit/centro/icons/tile-dark.svg"><img src="brand-kit/centro/icons/tile-light.svg" alt="CENTRO" width="96" height="96"></picture></p>

# librus-shell

Live: https://librus.app/ · https://doutrina.org/ · https://centro.doutrina.org/ · Brand: [brand-kit/](brand-kit/README.md) (SHKLR brand kit, rev 4, 22 Nov 2026).

**Build step 3 of 4** · Multi-flavor reader SPA (maintainers & volunteers)

---

## 📑 Table of contents

1. 🇺🇸 [English](#-english--build-step-3-of-4)
   1. 🎯 [Audience](#-audience)
   2. 🗺️ [Pipeline position](#-pipeline-position)
   3. 🌐 [Live flavors](#-live-flavors)
   4. 🧊 [Interface freeze](#-interface-freeze)
   5. 🧱 [What this repo owns](#-what-this-repo-owns)
   6. 🚀 [Local development](#-local-development)
   7. 🚢 [Deploy to hosts](#-deploy-to-hosts)
   8. 🎛️ [Flavors & feature flags](#️-flavors--feature-flags)
   9. 🤝 [How to help](#-how-to-help)
2. 🇧🇷 [Português](#-português--etapa-3-de-4)
   1. 🎯 [Público](#-público)
   2. 🗺️ [Posição no pipeline](#-posição-no-pipeline)
   3. 🌐 [Sabores ao vivo](#-sabores-ao-vivo)
   4. 🧊 [Congelamento da interface](#-congelamento-da-interface)
   5. 🧱 [O que este repo possui](#-o-que-este-repo-possui)
   6. 🚀 [Desenvolvimento local](#-desenvolvimento-local)
   7. 🚢 [Publicar nos hosts](#-publicar-nos-hosts)
   8. 🎛️ [Sabores e flags](#️-sabores-e-flags)
   9. 🤝 [Como ajudar](#-como-ajudar)

---

# 🇺🇸 English — Build step 3 of 4

Vanilla Vite SPA: library + four-pane reader (Ache · Leia · Consulte · Anote). One codebase ships **librus.app**, **doutrina.org**, and **centro.doutrina.org**.

## 🎯 Audience

1. Frontend / UX maintainers of the shell  
2. Volunteers testing flavors, PWA, and study UX  
3. Collaborators reviewing architecture before wider outreach  

**Not** an end-user manual — point readers at the live sites.

## 🗺️ Pipeline position

1. [`doutrina-content`](https://github.com/sergioSHKLR/doutrina-content) — Markdown source  
2. [`librus-linker`](https://github.com/sergioSHKLR/librus-linker) — provider links  
3. **This repo** — SPA + selective books → `dist` / PWA  
4. Host repos — GitHub Pages publish  

```text
doutrina-content  →  librus-linker  →  librus-shell  →  host Pages
     (1/4)              (2/4)             (3/4)            (4/4)
```

## 🌐 Live flavors

1. [librus.app](https://librus.app) — LIBRUS shelf  
2. [doutrina.org](https://doutrina.org) — Kardec codification  
3. [centro.doutrina.org](https://centro.doutrina.org) — center + codification  

Status: **BETA v0.9.14** — interface freeze **2026-09-10** (Páginas / Hypo / vine 2026-09-11; LDE `#book` 2026-09-12; overlay/tabs + Links 2026-09-14).

1. Narrow screens are **blocked** until landscape / a wider viewport (no reduced-mode bypass).  
2. Help is a 1×4 pane map from the bar; first visit is **How to** only (Device tab hidden).  
3. Chrome: theme · help · settings on the bar; **language** and version live in Settings.  
4. PDF comparison and JaaS (centro flavor) are **on**; profiles remain off. `build:lean` still drops PDF/JaaS.  
5. PWA is `display: standalone`. Fullscreen API is **off** on tall Android phones (known Chrome/OEM bug). Manual `#book-fs` remains on slates (Tab M9) and desktop. See [docs/KNOWN-LIMITATIONS.md](docs/KNOWN-LIMITATIONS.md).

## 🧊 Interface freeze

Chrome is frozen at **v0.9.9**; polish through **v0.9.14** (2026-09-10; Páginas / Hypo / vine 2026-09-11; LDE `#book` 2026-09-12; overlay under tabs + Links 2026-09-14). Spec: [docs/INTERFACE.md](docs/INTERFACE.md).

1. Do **not** add panes, bar items, Help beats, or flavor marks unless the freeze is lifted.  
2. Next work is **book presentation** (`#book` CSS, `public/books/`) and editorial in `doutrina-content` / `librus-linker`. LDE reader chrome (2026-09-12): voice rails, inline question numbers, Bible cites, in-book hash jumps, Consulte stamped hrefs. Shelf **BETA** on LDM · ESE · CEU · GEN only.  
3. Library CTA is `Ache · Leia · Consulte · Anote` / `Find · Read · Lookup · Note` on all flavors. Flavor marks are Google Drawings **Dark 1**: LIBRUS `#6aa84f` (`columns-4`) · DOUTRINA `#3c78d8` (`droplet`) · CENTRO `#cc0000` (`house-heart`). A4 brand sheets: [docs/brand/](docs/brand/). Mailbox: `sergio@doutrina.org` only.  

## 🧱 What this repo owns

1. `index.html` · `src/` · `public/flavors.json` · PWA assets  
2. Catalog + book HTML under `public/books/`  
3. GitHub Action that builds and pushes `dist/` to host repos  
4. **Does not** own editorial Markdown masters (step 1) or link-injection tooling (step 2)  

## 🚀 Local development

1. Requires **Node ≥ 20**. Family-wide OS install (Node, Python, pandoc, wkhtmltopdf): [`librus/GUIDE.md`](https://github.com/sergioSHKLR/librus/blob/main/GUIDE.md).  
2. Install and run a flavor:  

```bash
npm install
npm run dev:librus      # http://localhost:5174
npm run dev:doutrina   # http://localhost:5175
npm run dev:centro     # http://localhost:5176
```

3. Or `npm run dev` and force with `?flavor=doutrina`.  
4. Build: `npm run build` · `npm run build:full` · `npm run preview:librus` (etc.).  

## 🚢 Deploy to hosts

1. Workflow: [`.github/workflows/deploy-hosts.yml`](.github/workflows/deploy-hosts.yml)  
2. Triggers: push to `main` · `workflow_dispatch`  
3. Secret on **this** repo: `DEPLOY_TOKEN` (Contents R/W on `librus`, `doutrina`, `centro`)  
4. Publish writes `index.html` → `404.html`, `.nojekyll`, `CNAME`  
5. **centro** publish preserves `flavor.json`, `manual/`, `instance/` (not `assets/`)

## 🎛️ Flavors & feature flags

1. Edit **`public/flavors.json`** for hosts, brand, providers, JaaS.  
2. Flavor resolution order:  

   1. `?flavor=`  
   2. `VITE_FLAVOR` (per `dev:*` / deploy)  
   3. `localStorage.librus-flavor` (sticky only when env unset)  
   4. hostname map  
   5. `default`  

3. Flags (defaults): hypo · typo · providers · pdf · jaas **on**; profiles **off**. JaaS chrome is still **centro-only**.  

## 🤝 How to help

1. Run a flavor locally; file issues with viewport + flavor id.  
2. Propose UX fixes that keep **active study** (not passive media). Shell chrome is frozen — prefer book/CSS issues.  
3. Keep PRs focused; do not hand-edit host `dist/` — change the shell and deploy.  
4. New version: open [`/smoke.html`](https://librus.app/smoke.html) (reset + log). Markdown: [docs/SMOKE.md](docs/SMOKE.md).  

## 🏅 Credits

1. See [CREDITS.md](./CREDITS.md) — Sergio SHKLR (lead, git metrics) · Grok / xAI (assisted implementation & docs).  

---

# 🇧🇷 Português — Etapa 3 de 4

SPA Vite em vanilla: biblioteca + leitor em quatro painéis (Ache · Leia · Consulte · Anote). Um código publica **librus.app**, **doutrina.org** e **centro.doutrina.org**.

## 🎯 Público

1. Mantenedores frontend / UX do shell  
2. Voluntários que testam sabores, PWA e UX de estudo  
3. Colaboradores que avaliam a arquitetura antes de divulgação ampla  

**Não** é manual do leitor final — aponte para os sites ao vivo.

## 🗺️ Posição no pipeline

1. [`doutrina-content`](https://github.com/sergioSHKLR/doutrina-content) — fonte Markdown  
2. [`librus-linker`](https://github.com/sergioSHKLR/librus-linker) — ligações  
3. **Este repositório** — SPA + livros → `dist` / PWA  
4. Repos host — publicação Pages  

## 🌐 Sabores ao vivo

1. [librus.app](https://librus.app)  
2. [doutrina.org](https://doutrina.org)  
3. [centro.doutrina.org](https://centro.doutrina.org)  

Estado: **BETA v0.9.14** — interface congelada em **2026-09-10** (Páginas / Hypo / vine 2026-09-11; LDE `#book` 2026-09-12; overlay/abas + Links 2026-09-14).

1. Telas estreitas ficam **bloqueadas** até paisagem / viewport mais larga (sem atalho de modo reduzido).  
2. Ajuda é um mapa 1×4 das colunas, pela barra; primeira visita é só **Como usar** (aba Dispositivo oculta).  
3. Chrome: tema · ajuda · ajustes na barra; **idioma** e versão ficam em Ajustes.  
4. Comparação de PDF e JaaS (sabor centro) estão **ligados**; profiles continuam desligados. `build:lean` ainda omite PDF/JaaS.  
5. PWA é `standalone`. Sem Fullscreen API em celular Android alto (limitação conhecida). Botão manual no tablet (Tab M9) e no desktop. Ver [docs/KNOWN-LIMITATIONS.md](docs/KNOWN-LIMITATIONS.md).

## 🧊 Congelamento da interface

Chrome congelado em **v0.9.9**; polimento até **v0.9.14** (2026-09-10; Páginas / Hypo / vine 2026-09-11; LDE `#book` 2026-09-12; overlay sob as abas + Links 2026-09-14). Especificação: [docs/INTERFACE.md](docs/INTERFACE.md).

1. **Não** acrescentar painéis, itens de barra, beats de Ajuda ou marcas de sabor sem descongelar.  
2. Próximo trabalho: **apresentação dos livros** (CSS de `#book`, `public/books/`) e editorial em `doutrina-content` / `librus-linker`. LDE (2026-09-12): trilhos das vozes, números de pergunta na linha, cites, saltos `#`, Consulte pelo `href`. **BETA** só nas capas LDM · ESE · CEU · GEN.  
3. CTA da biblioteca: `Ache · Leia · Consulte · Anote` / `Find · Read · Lookup · Note` nos três sabores. Marcas Drawings Dark 1: LIBRUS `#6aa84f` (`columns-4`) · DOUTRINA `#3c78d8` (`droplet`) · CENTRO `#cc0000` (`house-heart`). Folhas A4: [docs/brand/](docs/brand/). Email: só `sergio@doutrina.org`.  

## 🧱 O que este repo possui

1. `index.html` · `src/` · `public/flavors.json` · PWA  
2. Catálogo + HTML dos livros em `public/books/`  
3. Action que compila e envia `dist/` aos hosts  
4. **Não** possui os masters editoriais (etapa 1) nem o linker (etapa 2)  

## 🚀 Desenvolvimento local

1. **Node ≥ 20**. Instalação por SO (Node, Python, pandoc, wkhtmltopdf): [`librus/GUIDE.md`](https://github.com/sergioSHKLR/librus/blob/main/GUIDE.md).  
2. Instale e rode um sabor:  

```bash
npm install
npm run dev:librus      # http://localhost:5174
npm run dev:doutrina   # http://localhost:5175
npm run dev:centro     # http://localhost:5176
```

3. Ou `npm run dev` com `?flavor=…`.  
4. Build: `npm run build` · `npm run build:full` · `npm run preview:…`.  

## 🚢 Publicar nos hosts

1. Workflow: [`.github/workflows/deploy-hosts.yml`](.github/workflows/deploy-hosts.yml)  
2. Gatilhos: push em `main` · `workflow_dispatch`  
3. Segredo neste repo: `DEPLOY_TOKEN`  
4. Publicação gera `404.html`, `.nojekyll`, `CNAME`  
5. Em **centro**, preserva `flavor.json`, `manual/`, `instance/`  

## 🎛️ Sabores e flags

1. Edite **`public/flavors.json`**.  
2. Ordem de resolução: `?flavor=` → `VITE_FLAVOR` → `localStorage` → hostname → `default`.  
3. Flags padrão: hypo · typo · providers · pdf · jaas **ligados**; profiles **desligados**. JaaS continua **só no sabor centro**.  

## 🤝 Como ajudar

1. Rode um sabor localmente; abra issues com viewport + id do sabor.  
2. Proponha UX que preserve **estudo ativo** (não mídia passiva). Chrome congelado — prefira issues de livro/CSS.  
3. PRs focados; não edite `dist/` nos hosts à mão — altere o shell e faça deploy.  
4. Nova versão: abra [`/smoke.html`](https://librus.app/smoke.html) (reset + log). Markdown: [docs/SMOKE.md](docs/SMOKE.md).  

## 🏅 Créditos

1. Ver [CREDITS.md](./CREDITS.md) — Sergio SHKLR (líder, métricas git) · Grok / xAI (implementação e docs assistidos).  
