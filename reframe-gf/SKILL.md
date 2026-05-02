---
name: reframe-gf
description: Selecionar e migrar entre bibliotecas de UI (12 mapeadas — shadcn/ui, Aceternity, Magic UI, DaisyUI, HeroUI, Chakra, Flowbite, Preline, Park UI, Origin UI, Headless UI, Cult UI). Conduz decisão por perguntas, gera guia de implementação mobile-first alinhado ao stack default do Friol.ai (Next.js 14 + Tailwind + Radix). Acionar quando o usuário disser "que biblioteca usar", "trocar UI", "migrar componentes", "redesign de landing/dash", ou /reframe-gf.
trigger: /reframe-gf
author: Guilherme Friol — Friol.ai
---

# Reframe GF

Skill de seleção e migração de bibliotecas de UI. Cobre 12 libs comuns no ecossistema React/Tailwind e produz um plano de implementação **mobile-first** já contextualizado para o stack default do Friol.ai (Next.js 14 App Router + TypeScript + Tailwind 3 + Radix).

## Quando acionar

- Usuário pergunta qual biblioteca usar para um projeto novo.
- Pede para "redesenhar" / "modernizar" / "trocar a UI" de uma página existente.
- Pede landing page, dashboard, ou marketing site e ainda não fixou a stack visual.
- Comando explícito: `/reframe-gf`.

## Fluxo de uso

1. **Perguntar em ordem** as questões de decisão (parar cedo se 1-2 libs já forem evidentes).
2. **Mostrar o quadro comparativo** com as candidatas filtradas.
3. **Pedir confirmação** da lib escolhida.
4. **Emitir o guia de implementação** correspondente, adaptado ao projeto real (rotas, componentes existentes, tema atual).

## Perguntas de decisão

Pergunte na ordem; pare quando a resposta já isolar a escolha:

1. **Stack atual?** React/Next.js, Vue, Svelte, HTML puro, ou greenfield?
2. **Tipo de superfície?** Landing page, dashboard/app interno, marketing site multi-página, ou componente isolado?
3. **Prioridade dominante?** Velocidade de entrega · animação cinematográfica · controle total de design · acessibilidade · estética enterprise.
4. **Já usa Tailwind?** Se não, opções sem-Tailwind (Chakra, HeroUI) sobem.
5. **Tema?** Light only, dark only, ou ambos?
6. **Restrição de licença/custo?** Tudo free, ou pode usar tier Pro de Aceternity/Magic/Flowbite?
7. **Stack do Friol.ai já é default?** Se sim, shadcn/ui + Radix já é a base — perguntar apenas se quer **complemento** (animação via Magic/Aceternity, variantes via Origin).

## Quadro comparativo

| Lib | Estilização | Animação | Setup | Encaixa bem em | Custo |
|---|---|---|---|---|---|
| shadcn/ui | Tailwind + Radix | Mínima | Médio | Apps, dashboards, base do Friol.ai | Free |
| Aceternity UI | Tailwind + Framer Motion | Pesada, cinematográfica | Fácil (copy-paste) | Landing animada, hero impactante | Free / Pro |
| Magic UI | Tailwind + Motion | Polida, intencional | Fácil (CLI shadcn) | SaaS marketing, landing premium | Free / Pro |
| DaisyUI | Plugin Tailwind | Transições CSS | Trivial | Protótipo rápido, agnóstico de framework | Free |
| HeroUI | Tailwind + React Aria | Built-in suaves | Fácil | App React acessível | Free |
| Chakra UI | CSS-in-JS (Emotion) | Built-in | Fácil | Time sem Tailwind, app temático | Free |
| Flowbite | Plugin Tailwind | Transições CSS | Trivial | Multi-framework, look corporativo | Free / Pro |
| Preline UI | Plugin Tailwind | CSS + JS leve | Trivial | SaaS marketing, foco em velocidade | Free / Pro |
| Park UI | Tailwind + Ark UI | Mínima | Médio | Design system multi-framework | Free |
| Origin UI | Tailwind + shadcn | Mínima | Fácil | Quem quer 400+ variantes prontas | Free |
| Headless UI | Tailwind custom | Custom (Transition) | Médio-Difícil | Controle total, design proprietário | Free |
| Cult UI | Tailwind + shadcn | Moderna, sutil | Médio | Produtos AI, full-stack | Free |

### Atalhos por prioridade

- **Setup mais rápido:** DaisyUI, Preline UI.
- **Animação cinematográfica:** Aceternity UI, Magic UI.
- **Controle máximo:** Headless UI, shadcn/ui.
- **Mais componentes prontos:** Origin UI (400+).
- **Multi-framework (React + Vue + Svelte):** Park UI, DaisyUI, Flowbite.
- **Estética AI/produto técnico:** Cult UI, Magic UI.
- **Acessibilidade nativa:** HeroUI, Chakra UI, shadcn/ui (Radix).
- **Look enterprise/corporativo:** Flowbite, shadcn/ui.

## Princípios transversais (aplicar sempre)

Independente da lib escolhida, todo guia gerado deve respeitar:

- **Mobile-first.** Começar pelo breakpoint `base` (sm/md são extensões), não o contrário.
- **Container responsivo.** `max-w-6xl mx-auto` com padding horizontal `px-4 sm:px-6 lg:px-8`.
- **Hierarquia tipográfica clara.** Hero `text-4xl sm:text-5xl md:text-6xl` → seções `text-2xl md:text-3xl` → corpo `text-base md:text-lg`.
- **Espaçamento consistente.** Seções `py-16 md:py-24`. Sem números mágicos fora da escala Tailwind.
- **Estados completos.** Hover, focus-visible, active, disabled, loading, empty, error — todos os 7.
- **Acessibilidade.** Contraste AA mínimo, foco visível, navegação por teclado, `aria-*` onde a semântica HTML não basta.
- **Performance.** `next/image` para imagens, `next/font` para tipografia, lazy load de seções pesadas.
- **Reduced motion.** Toda animação dentro de `@media (prefers-reduced-motion: no-preference)`.
- **Modular.** Cada seção da página é um componente próprio em `/components/sections`.

## Guias por framework

Ao confirmar a lib escolhida, emitir um guia estruturado nos blocos abaixo. O guia é **um briefing de implementação**, não código pronto.

---

### shadcn/ui

**Stack:** React, Tailwind CSS, Radix UI primitives.
**Instalação:** `npx shadcn@latest init`.
**Site:** ui.shadcn.com.

**Quando escolher:** base default do Friol.ai. Apps, dashboards, ferramentas internas, qualquer coisa que precise componentização forte com primitivas acessíveis.

**Arquitetura sugerida:**
- Next.js 14 App Router; server components por padrão, client component só quando há interatividade real.
- `/app` rotas · `/components/ui` primitivas shadcn · `/components/sections` blocos de página · `/lib` utilitários (incluindo `cn`).
- Tema via CSS variables (`--background`, `--foreground`, `--primary` etc.) no `globals.css`.

**Direção visual:**
- Minimalista, whitespace generoso, paleta neutra com **um** accent forte para CTAs.
- Tipografia geométrica sem-serifa (Geist Sans é o default natural).
- Dark mode via `next-themes` + provider shadcn.

**Componentes-base a instalar primeiro:** Button, Card, Input, Label, Dialog, Sheet, Dropdown Menu, Tabs, Accordion, Separator, Badge, Avatar.

**Seções típicas:** navbar sticky com `Sheet` no mobile · hero · prova social (logo cloud) · features em `Card` (grid 1→3 colunas) · how-it-works em 3 passos · testimonials · pricing com `Card` + ring no plano destacado · FAQ com `Accordion` · CTA · footer.

---

### Aceternity UI

**Stack:** React + Tailwind + Framer Motion.
**Instalação:** copy-paste ou `npx shadcn@latest add [component]`.
**Site:** ui.aceternity.com.

**Quando escolher:** landing page que precisa **impressionar visualmente** — hero com efeito Spotlight/Lamp, scroll cinematográfico, demo de produto.

**Arquitetura:**
- Componentes copy-paste em `/components/aceternity`.
- Framer Motion como motor de animação.
- Client components nas seções animadas; resto pode ser server.

**Direção visual:**
- Tema dark dominante (`bg-slate-950` / `bg-black`).
- Acentos com glow (cyan, violet, emerald).
- Glassmorphism, gradientes em camadas, ruído sutil para textura.
- Tipografia grande no hero (`text-6xl md:text-7xl`).

**Componentes assinatura:** Spotlight, Lamp, BackgroundBeams, Meteors, BentoGrid, 3DCard, ParallaxScroll, InfiniteMovingCards, AnimatedTestimonials, TracingBeam, HoverBorderGradient, MovingBorder, TextGenerateEffect, TypewriterEffect.

**Regras de animação:**
- Stagger de 0.15s entre elementos do hero.
- `whileInView` para reveals em scroll (fade + leve scale).
- Apenas `transform` e `opacity`. `will-change` onde fizer sentido.
- Respeitar `prefers-reduced-motion`.
- Mobile: desligar partículas/meteoros pesados.

---

### Magic UI

**Stack:** React + TypeScript + Tailwind + Motion (Framer).
**Instalação:** `npx shadcn@latest add [component]` (compatível com CLI shadcn).
**Site:** magicui.design.

**Quando escolher:** SaaS marketing moderno, estética Linear/Vercel, animação **intencional** (não cinematográfica).

**Arquitetura:**
- Componentes Magic UI em `/components/magicui`.
- Server components onde possível; client apenas para componentes animados.

**Direção visual:**
- Light ou dark com toggle suave.
- Movimento contido — guia atenção, não rouba a cena.
- **Uma** cor signature (blue-500, violet-500 ou emerald-500).
- Sans geométrica para títulos, sans clássica para corpo.

**Componentes assinatura:** ShimmerButton, AnimatedGradientText, NumberTicker, DotPattern, GridPattern, MagicCard, BentoGrid, AnimatedList, NeonGradientCard, BorderBeam, AnimatedShinyText, Particles, Marquee, BlurIn, FadeIn.

**Estratégia:** BlurIn / FadeIn nas seções, NumberTicker para métricas, Marquee para logo cloud, transições <600ms com ease-out.

---

### DaisyUI

**Stack:** plugin Tailwind, agnóstico de framework.
**Instalação:** `npm i -D daisyui` + adicionar no `tailwind.config`.
**Site:** daisyui.com.

**Quando escolher:** protótipo rápido, projeto sem React, ou time pequeno que quer zero CSS custom.

**Arquitetura:**
- Escolher um tema base (`winter`, `night`, `corporate`, `business`) e customizar cores no `tailwind.config`.
- Usar classes semânticas DaisyUI (`btn`, `card`, `hero`, `navbar`, `stats`, `steps`, `collapse`).

**Direção visual:**
- Deixa o sistema de design da DaisyUI fazer o trabalho — não brigar.
- Spacing `p-8 a p-16` por seção.
- Tipografia via `prose` para áreas de conteúdo.

**Sem JS extra** — tudo são classes CSS, então funciona até com Astro/HTML puro.

---

### HeroUI (ex-NextUI)

**Stack:** React + Tailwind + React Aria.
**Instalação:** `npm i @heroui/react`.
**Site:** heroui.com.

**Quando escolher:** app React em que **acessibilidade nativa** é prioridade (React Aria é referência), com estética suave/moderna.

**Arquitetura:**
- `HeroUIProvider` no root.
- Imports tree-shakeable (`import { Button } from '@heroui/react'`).

**Direção visual:**
- Cantos arredondados, sombras suaves, blur leve.
- Light mode default com toggle dark.
- Transições smooth nativas.

**Componentes-base:** Navbar, Button, Card, Input, Modal, Tabs, Accordion, Avatar, Chip, Listbox, User.

---

### Chakra UI

**Stack:** React + Emotion (CSS-in-JS).
**Instalação:** `npm i @chakra-ui/react`.
**Site:** chakra-ui.com.

**Quando escolher:** time **sem Tailwind**, ou que prefere theme tokens em JS sobre classes utilitárias.

**Arquitetura:**
- `ChakraProvider` no root.
- Tema customizado via `extendTheme` em `/theme`.
- `useColorMode` / `useColorModeValue` para light/dark.

**Direção visual:**
- Defaults polidos, paleta limpa.
- Spacing via escala `4, 8, 12, 16, 20, 24`.
- Componentes tipográficos: `Heading`, `Text`.

**Componentes-base:** `Flex`, `Stack`, `SimpleGrid`, `Card`, `Button`, `Heading`, `Text`, `Image`, `Icon`, `Accordion`, `Stat`, `Badge`.

---

### Flowbite

**Stack:** plugin Tailwind, com bindings React/Vue/Svelte/Angular.
**Instalação:** `npm i flowbite flowbite-react`.
**Site:** flowbite.com.

**Quando escolher:** look **enterprise/corporate**, conversão B2B, multi-framework.

**Arquitetura:**
- Plugin Flowbite no `tailwind.config` para estilos interativos.
- Componentes React via `flowbite-react` (Navbar, Button, Card, Footer, Accordion).

**Direção visual:**
- Paleta neutra fria (slate/gray) + accent forte de marca.
- Hierarquia clara, foco em legibilidade.
- Estética conservadora — confiável e profissional.

---

### Preline UI

**Stack:** plugin Tailwind, HTML-first com plugins React/Vue.
**Instalação:** `npm i preline` + adicionar no `tailwind.config`.
**Site:** preline.co.

**Quando escolher:** SaaS marketing com foco em **velocidade de entrega**.

**Arquitetura:**
- Plugin Preline no Tailwind.
- Padrões HTML class-based, JS mínimo para interativos (dropdown, modal, accordion).

**Direção visual:**
- Estética SaaS moderna: linhas limpas, espaçamento amplo, profissional.
- Base neutra (white/slate) + accent vibrante para CTA.
- Paddings `py-16 a py-24`.

---

### Park UI

**Stack:** React/Vue/Solid + Ark UI (headless) + Tailwind CSS.
**Instalação:** copy-paste estilo shadcn.
**Site:** park-ui.com.

**Quando escolher:** quer construir um **design system** próprio com base sólida e **multi-framework**.

**Arquitetura:**
- Componentes Park UI em `/components/ui`.
- Ark UI fornece a primitiva headless; Park UI dá o estilo Tailwind por cima.

**Direção visual:**
- Sofisticada e sistemática — qualidade de design system.
- Paleta neutra com accent deliberado.
- Tokens de spacing e sizing consistentes.

---

### Origin UI

**Stack:** React + Tailwind + base shadcn/ui.
**Instalação:** copy-paste (400+ componentes free).
**Site:** originui.com.

**Quando escolher:** **complemento** ao shadcn — quando precisa de muitas variantes prontas (10+ navbars diferentes, 15+ heros, etc.) sem inventar.

**Arquitetura:**
- shadcn/ui como base.
- Componentes Origin UI extendem padrões shadcn em `/components/ui`.

**Direção:** escolher um **subset coeso** de variantes que case com a marca — não misturar estilos conflitantes.

---

### Headless UI

**Stack:** React/Vue, primitivas sem estilo.
**Instalação:** `npm i @headlessui/react`.
**Site:** headlessui.com.

**Quando escolher:** quer **controle total** do visual — design proprietário, brand forte, time com designer dedicado.

**Arquitetura:**
- Primitivas Headless UI (Dialog, Menu, Disclosure, Listbox, Combobox, Tabs, Switch, RadioGroup, Transition).
- Estilização 100% via Tailwind classes; nada vem por padrão.

**Direção visual:** o que vocês decidirem — sem opinião embutida.

**Trade-off:** mais trabalho upfront, mais flexibilidade. Não escolher se o objetivo é entregar rápido.

---

### Cult UI

**Stack:** React + Tailwind + base shadcn.
**Instalação:** copy-paste.
**Site:** cult-ui.com.

**Quando escolher:** **produto AI**, app técnico moderno, full-stack — estética jovem mas refinada.

**Arquitetura:**
- shadcn como base.
- Componentes Cult UI em `/components/cult`.
- Animações sutis nativas (Framer Motion).

**Direção visual:** moderna e técnica — gradientes contidos, dark dominante, micro-interações precisas.

## Migração entre libs

Quando o pedido é **trocar de lib** (não escolher do zero):

1. **Mapear o componente atual.** Listar Buttons, Cards, Inputs, Modais usados, com props que importam (variants, sizes).
2. **Mapear pra lib alvo.** Para cada componente atual, indicar o equivalente na nova lib (e o gap, se houver).
3. **Migrar por seção, não por componente.** Trocar uma seção inteira de cada vez evita estado misto inconsistente.
4. **Manter tema centralizado.** Antes de migrar, garantir que cores/typography/spacing estão em tokens — assim a migração fica em um único arquivo de config.
5. **Snapshot antes/depois.** Capturar screenshot da versão atual antes de começar (use `/design-gf` para isso). Compara visualmente o resultado.

## Saída esperada

Quando esta skill for invocada e o usuário confirmar uma lib, retornar **um documento estruturado** com:

1. **Lib escolhida + justificativa** (1 parágrafo).
2. **Stack/install/site** (3 linhas).
3. **Arquitetura sugerida** (estrutura de pastas, providers, configs).
4. **Direção visual** (paleta, tipografia, espaçamento, modo escuro).
5. **Componentes-base a instalar primeiro.**
6. **Seções da página com componentes mapeados.**
7. **Princípios mobile-first aplicados (checklist).**
8. **Próximos passos** (3 a 5 itens acionáveis).

---

*Skill de Guilherme Friol — Friol.ai. Defaults assumem Next.js 14 + Tailwind 3 + Radix; revisar antes de aplicar em projeto fora desse stack.*
