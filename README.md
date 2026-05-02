# claude-skills-design

> Skills brasileiras de design e UX para Claude Code, criadas por **Guilherme Friol** ([Friol.ai](https://www.friol.ai)).

Conjunto de skills para auditar e iterar interfaces web direto pelo Claude Code, sem sair do terminal. Criadas e mantidas integralmente por **Guilherme Friol** — todo o conteúdo, rubrica e código deste repositório é autoria minha.

## O que tem aqui

### `design-gf` — Auditoria visual via Playwright

Captura screenshots em três viewports (mobile 375 / tablet 768 / desktop 1280) e avalia contra rubrica de **10 critérios**:

1. Mobile-first responsivo (peso 2×)
2. Hierarquia visual e tipografia
3. Espaçamento e alinhamento
4. Cor e contraste (WCAG AA mínimo)
5. Estados completos (peso 2×) — hover, focus, loading, empty, error
6. Acessibilidade visível
7. Idiomas Tailwind / Radix (se aplicável)
8. Consistência de marca
9. Performance e layout shift
10. Detalhes finais

Como acionar:

- "revisa o design"
- "audita a UI"
- "como está a tela X"
- "/design-gf [rota]" ou "/design-gf [url]"

A saída é um relatório em markdown com nota X/30, top 3 fixes priorizados (impacto × esforço), observações por viewport, próximos passos.

### `reframe-gf` — Seleção de biblioteca de UI

Conduz a decisão entre **12 bibliotecas** (shadcn/ui, Aceternity, Magic UI, DaisyUI, HeroUI, Chakra, Flowbite, Preline, Park UI, Origin UI, Headless UI, Cult UI). Pergunta sobre tipo de produto, nível de customização, animação esperada, tempo disponível, e gera plano de implementação **mobile-first**.

Como acionar:

- "que biblioteca usar"
- "trocar UI"
- "migrar componentes"
- "redesign de landing/dash"
- "/reframe-gf"

## Como instalar

Em todos os seus projetos (instalação global no usuário):

```bash
git clone https://github.com/guilhermefriol/claude-skills-design /tmp/skills-tmp
cp -r /tmp/skills-tmp/design-gf ~/.claude/skills/
cp -r /tmp/skills-tmp/reframe-gf ~/.claude/skills/
rm -rf /tmp/skills-tmp
```

Em um projeto específico:

```bash
git clone https://github.com/guilhermefriol/claude-skills-design /caminho/projeto/.claude/skills/claude-skills-design
```

Após instalar, as skills aparecem automaticamente na próxima sessão. Você pode chamá-las pelos atalhos `/design-gf` e `/reframe-gf`.

## Pré-requisitos

- **`design-gf`** depende da skill `webapp-testing` (Playwright). Se Playwright não estiver instalado, a skill pede para você instalar antes de capturar.
- **`reframe-gf`** é totalmente conversacional, sem dependências externas.

## Stack de referência

As skills foram calibradas para **Next.js 14 (App Router) + TypeScript + Tailwind 3 + Radix UI**, que é o stack padrão dos meus projetos. Para outros stacks:

- O critério #7 da `design-gf` ("Idiomas Tailwind / Radix") deve ser ignorado ou adaptado.
- As recomendações de `reframe-gf` continuam relevantes — cobrem React e várias toolchains.

## Filosofia

- **Mobile-first**: viewport 375 não é "responsivo polido depois", é o ponto de partida.
- **Tap targets ≥ 44 × 44 px**: regra dura, não sugestão.
- **Contraste WCAG AA mínimo**: 4.5:1 para corpo, 3:1 para títulos grandes.
- **Sem dark patterns**: nenhuma rubrica recompensa modal abusivo, scroll-jack ou parallax pesado.
- **Estados completos**: hover, focus-visible, loading, empty, error — todos auditados.
- **Saída acionável**: cada relatório termina com lista de fixes, não com "considerar melhorar".

## Licença

[MIT](LICENSE) — você pode usar, modificar e redistribuir livremente, incluindo para uso comercial. Mantenha o crédito do autor.

## Como contribuir

Issues e pull requests são bem-vindos. Casos especialmente úteis:

- Novas heurísticas para `design-gf` (acessibilidade automatizada via axe-core, performance via Lighthouse, motion via `prefers-reduced-motion`).
- Bibliotecas adicionais para `reframe-gf` (Mantine, Tremor, NextUI, Material Tailwind, etc.).
- Variações de stack (Vite + React, Astro, Remix, SolidStart).

## Autor

**Guilherme Friol** — operador do [Friol.ai](https://www.friol.ai), plataforma brasileira de IA soberana sobre base de conhecimento corporativo.

GitHub: [@guilhermefriol](https://github.com/guilhermefriol)
