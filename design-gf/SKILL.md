---
name: design-gf
description: Auditoria de qualidade visual e UX em interfaces web. Captura screenshots em viewports mobile/tablet/desktop via Playwright e avalia contra rubrica de 10 critérios (mobile-first, hierarquia, spacing, contraste, estados, a11y, brand, performance, idiomas Tailwind/Radix). Acionar quando o usuário disser "revisa o design", "audita a UI", "como está a tela X", "melhora visual", ou /design-gf.
trigger: /design-gf
author: Guilherme Friol — Friol.ai
---

# Design GF

Skill de QA visual para frontend. Roda contra uma URL local ou rota relativa, captura screenshots em 3 viewports, aplica uma rubrica de 10 critérios e devolve um relatório acionável com correções priorizadas.

## Quando acionar

- Usuário pede para "revisar o design" ou "auditar a UI" de uma página.
- Acabou de implementar um componente/seção e quer crítica antes de mergear.
- Pede comparação antes/depois numa migração de UI (ver `/reframe-gf`).
- Comando explícito: `/design-gf [rota]` ou `/design-gf [url]`.

## Pré-requisitos

- Skill `webapp-testing` disponível (Playwright). Se não estiver instalado, sugerir ao usuário e parar.
- Dev server rodando (Next.js, Vite, etc.) **ou** URL pública. Se nenhum, perguntar ao usuário se quer subir o dev server.

## Fluxo de execução

### 1. Determinar URL alvo

- Se argumento começa com `http://` ou `https://`: usa direto.
- Se é caminho relativo (`/dashboard`, `/login`): detecta dev server local na ordem `localhost:3000 → 3001 → 5173 → 8080` e concatena.
- Se sem argumento: pergunta a rota ao usuário, ou tenta `/`.

### 2. Capturar screenshots

Usar a skill `webapp-testing` (Playwright) com 3 viewports:

| Viewport | Width × Height | Device emulation |
|---|---|---|
| Mobile | 375 × 812 | iPhone X-class |
| Tablet | 768 × 1024 | iPad portrait |
| Desktop | 1280 × 800 | Laptop padrão |

Para cada viewport: capturar **fullpage** (não só viewport visível). Salvar em `/tmp/design-gf/<timestamp>/<viewport>.png`.

Custo aproximado: ~2.500 tokens por imagem ao avaliar (Claude vision). 3 viewports = ~7.500 tokens. Avisar antes de capturar mais de 3 rotas.

### 3. Aplicar rubrica

Ler cada screenshot e avaliar contra os **10 critérios** abaixo. Atribuir nota **0-3** a cada (0 = quebrado, 1 = ruim, 2 = aceitável, 3 = bom). Justificar com observação concreta — não usar generalidades.

#### Rubrica de 10 critérios

**1. Mobile-first responsivo (peso 2x)**
- Conteúdo legível sem zoom no viewport 375.
- Sem overflow horizontal.
- Tap targets ≥ 44×44 px.
- Menu mobile presente e funcional (hamburger / sheet).
- Imagens não estouram container.

**2. Hierarquia visual e tipografia**
- Existe **um** ponto focal claro por seção.
- Escala tipográfica consistente (não há 7 tamanhos diferentes).
- Pesos usados com propósito (regular vs medium vs bold, não aleatório).
- Line-height confortável (1.4-1.7 para corpo, 1.1-1.3 para títulos grandes).
- Comprimento de linha ≤ 75 caracteres em corpo.

**3. Espaçamento e alinhamento**
- Spacing segue uma escala (Tailwind 4/8/12/16/24/32...).
- Elementos relacionados estão agrupados (proximidade).
- Margens consistentes entre seções similares.
- Sem "ilhas" — tudo alinha em uma grid implícita ou explícita.
- Padding interno de cards/botões respira.

**4. Cor e contraste**
- Texto sobre fundo: contraste WCAG AA mínimo (4.5:1 corpo, 3:1 títulos grandes).
- Não depende **só** de cor pra transmitir significado (estados de erro/sucesso).
- Paleta limitada (1 primária + 1 accent + neutros).
- Dark mode (se houver) preserva hierarquia, não é só "inverter cores".

**5. Estados completos (peso 2x)**
Verificar visualmente ou inferir do código se existem:
- Hover, focus-visible, active, disabled.
- Loading (skeleton, spinner, ou progressivo).
- Empty state (lista vazia, busca sem resultado).
- Error state (form, fetch, validação).

**6. Acessibilidade visível**
- Foco de teclado **visível** (não `outline: none` sem substituto).
- Contraste de foco suficiente.
- Ícones-only com label acessível (inferir do markup).
- Form labels associados a inputs.
- Hierarquia de heading não pula níveis (h1 → h3 sem h2).

**7. Idiomas Tailwind / Radix (se aplicável)**
- Sem inline styles desnecessários — tudo via classes Tailwind.
- Sem números mágicos fora da escala (`p-[13px]` é red flag).
- Componentes interativos usam primitivas Radix quando há equivalente (Dialog, Dropdown, Tooltip, Popover, Select, Tabs).
- `cn()` ou `clsx` para condicionais; sem string concat de classes.

**8. Consistência de marca / Friol.ai**
Quando a página é do Friol.ai:
- Logo Friol.ai presente onde apropriado (header, footer).
- Paleta alinhada à identidade do produto.
- Tom de voz do conteúdo bate com posicionamento (IA soberana, on-prem, LGPD).
- Componentes seguem o mesmo design language em toda a app.

**9. Performance e layout shift**
- Imagens declaram dimensões (`width`/`height` ou aspect-ratio) — sem layout shift.
- Fontes web carregam com `font-display: swap` ou `next/font`.
- Conteúdo above-the-fold não depende de JS para renderizar.
- Animações usam `transform` / `opacity` (não `width`/`top`).

**10. Detalhes finais**
- Sem texto cortado / overflow não tratado.
- Sem "lorem ipsum" ou placeholder vazado.
- Sem botões fantasma (sem ação visível).
- Sem console errors (verificar via Playwright).
- Favicon e metadata presentes (head check).

### 4. Compor relatório

Gerar markdown estruturado:

```markdown
# Design QC — [rota] — [data]

## Score geral: [X / 30] (peso aplicado em #1 e #5)

| # | Critério | Score | Observação |
|---|---|---|---|
| 1 | Mobile-first | x/3 | ... |
| 2 | Hierarquia/tipografia | x/3 | ... |
...

## Top 3 fixes (impacto × esforço)

1. **[título do problema]** — [descrição] — `[arquivo:linha se identificável]`
2. ...

## Observações por viewport

### Mobile (375)
- ...

### Tablet (768)
- ...

### Desktop (1280)
- ...

## Próximos passos sugeridos

- [ ] Fix 1
- [ ] Fix 2
- [ ] Reauditar após aplicar com `/design-gf [rota]`
```

### 5. Ações pós-relatório

- Se score < 18/30: sugerir refatoração antes de aprovar.
- Se score 18-24: aprovar com ressalvas listadas.
- Se score ≥ 25: aprovado, listar fixes opcionais.
- **Sempre** salvar o relatório em `/tmp/design-gf/<timestamp>/report.md` para histórico.

## Modo comparativo (antes/depois)

Quando invocado com `--diff <pasta-anterior>`:

1. Lê screenshots da pasta anterior.
2. Captura nova versão.
3. Compara lado a lado por viewport.
4. Identifica:
   - Regressões (algo que estava bom piorou).
   - Melhorias (algo que estava ruim corrigiu).
   - Mudanças neutras (apenas estética sem impacto na rubrica).

Útil em PR review e migrações de UI.

## Limitações

- **Não substitui teste de a11y automatizado.** Recomendar `axe-core` ou `pa11y` em CI para cobertura mecânica.
- **Não testa interação real.** Avalia estado renderizado; estados que dependem de hover/click precisam de captura adicional.
- **Não mede performance real.** Heurísticas visuais; usar Lighthouse para métricas Core Web Vitals.
- **Avaliação subjetiva** em itens como "hierarquia" e "consistência de marca". Reportar como observação, não verdade absoluta.

## Anti-padrões a sinalizar

Quando detectados, listar explicitamente — esses são bugs disfarçados de feature:

- `outline: none` sem substituto de foco.
- Texto cinza claro sobre branco (contraste < 3:1).
- Tap targets < 44px no mobile.
- Modal sem trap de foco / sem fechamento por Esc.
- Form sem `<label>`.
- Botão como `<div>` clicável.
- Hierarquia de heading quebrada (`<h1>` ausente, ou `<h1>` múltiplos).
- `position: fixed` cobrindo conteúdo no mobile.
- Animação infinita sem pausa em `prefers-reduced-motion`.
- Carrossel auto-play sem controle de pausa.

## Exemplo de invocação

```
Usuário: /design-gf /pricing

Skill:
  1. Detecta dev server em localhost:3000.
  2. Captura 3 screenshots de http://localhost:3000/pricing.
  3. Salva em /tmp/design-gf/2026-04-29-13-42/.
  4. Lê e avalia cada uma.
  5. Devolve report.md com score 22/30, top 3 fixes,
     observações por viewport, próximos passos.
```

---

*Skill de Guilherme Friol — Friol.ai. Defaults assumem stack Friol.ai (Next.js 14 + Tailwind 3 + Radix). Para outros stacks, ignorar o critério #7 ou adaptar.*
