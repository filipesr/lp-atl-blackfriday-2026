# Black Friday Atlantico 2026

Landing page da Black Friday 2026 da AtlanticoShop (19 a 21 de novembro): hero, categorias, carrossel de ofertas e um aviso de compra só na loja física, com texto diferente para o Paraguai e para o Brasil.

**Demo:** https://lp-atl-blackfriday-2026.vercel.app

![Screenshot — Black Friday Atlantico 2026](screenshot.png)

## O que é

Uma página de campanha para levar o público das redes sociais para as lojas físicas durante a Black Friday. As ofertas valem só no balcão: nesses dias o site da loja não aceita pedidos online. Por isso, qualquer clique na página (num produto, num botão "Comprar ahora", no banner) abre um aviso explicando isso, em vez de mandar a pessoa para um carrinho que não vai funcionar.

O layout segue o mockup da agência: uma arte para desktop e outra para mobile, trocadas por `<picture>` abaixo de 1024px. As ofertas aparecem numa grade de cinco no desktop e num carrossel com scroll-snap no mobile.

## Funcionalidades

- Hero, categorias, ofertas (grade de cinco no desktop, carrossel com scroll-snap no mobile), faixa de benefícios (só desktop) e banner final
- Arte separada para desktop e mobile em cada bloco, trocada por `<picture>` abaixo de 1024px
- Aviso de "compra só na loja física" aberto por qualquer clique na página, com texto por país
- Links do logo e das redes sociais (Instagram, Facebook, TikTok) que navegam de verdade

### Um deploy, dois países

O mesmo deploy atende os dois domínios. `app/site.ts` decide pelo hostname: terminou em `.br`, é o site do Brasil; qualquer outro (inclusive `localhost`) é o do Paraguai.

| | Paraguai | Brasil |
| --- | --- | --- |
| Aviso | *Precios sin IVA* — oferta só na loja física | Preços só na loja; sem envio para o Brasil |
| Link do logo | atlanticoshop.com.py | atlanticoshop.com.br |

Para testar o outro país localmente, use `?site=br` ou `?site=py` na URL.

O servidor renderiza sempre a versão PY; o link do logo é corrigido na hidratação com `useSyncExternalStore`, e o aviso só lê o domínio quando é aberto, no cliente. Assim o HTML do servidor e o do navegador nunca divergem.

### Detalhes

- **Captura do clique:** o aviso escuta `click` na fase de captura do `document`. Links que precisam navegar de verdade (logo e redes sociais) levam `data-no-modal` e passam direto.
- **Imagens:** tudo em WebP servido pelo `next/image`; o hero é carregado com `fetchPriority="high"`.

## Stack

| Camada | Tecnologia |
| --- | --- |
| Framework | Next.js 16 (App Router) |
| UI | React 19 |
| Estilo | Tailwind CSS 4 |
| Fontes | Barlow e Barlow Condensed (`next/font`) |
| Deploy | Vercel |

Sem banco, sem API e sem variáveis de ambiente.

## Estrutura do projeto

```
app/
  page.tsx             # página inteira e o array `offers`
  offers-carousel.tsx  # carrossel mobile
  store-modal.tsx      # aviso de compra na loja, textos por país
  store-link.tsx       # link do logo que segue o domínio
  site.ts              # detecção de país pelo hostname
public/images/         # artes desktop e mobile (WebP)
public/products/       # fotos dos produtos
docs/                  # mockups da agência (LANDING.zip, LANDING-mobile.zip)
```

## Rodando localmente

Pré-requisitos: Node.js e npm (o repo usa `package-lock.json`).

```bash
npm install
npm run dev
```

### Trocando as ofertas

Os produtos ficam no array `offers`, no topo de `app/page.tsx`, e as fotos em `public/products/`. Os textos do aviso de cada país estão em `app/store-modal.tsx`.

## Documentação

Os mockups originais da agência estão em [docs/LANDING.zip](docs/LANDING.zip) (desktop) e [docs/LANDING-mobile.zip](docs/LANDING-mobile.zip).
