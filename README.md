# claude-skills-design

Skills de design e UX para [Claude Code](https://docs.anthropic.com/claude/docs/claude-code) e Claude.ai. Foco em frontend web brasileiro com stack moderno (Next.js + Tailwind + Radix), mas adaptáveis a qualquer stack.

## Skills inclusas

### `design-gf` — Auditoria visual via Playwright

Captura screenshots em três viewports (mobile 375 / tablet 768 / desktop 1280) e avalia contra rubrica de **10 critérios**: mobile-first, hierarquia visual, espaçamento, contraste, estados, acessibilidade, idiomas Tailwind/Radix, consistência de marca, performance e detalhes finais.

**Acionar com**:
- "revisa o design"
- "audita a UI"
- "como está a tela X"
- `/design-gf [rota]` ou `/design-gf [url]`

Saída: relatório markdown com score (X/30), top 3 fixes priorizados (impacto × esforço), observações por viewport, próximos passos.

### `reframe-gf` — Seleção de biblioteca de UI

Conduz decisão entre **12 bibliotecas** (shadcn/ui, Aceternity, Magic UI, DaisyUI, HeroUI, Chakra, Flowbite, Preline, Park UI, Origin UI, Headless UI, Cult UI). Pergunta sobre tipo de produto, nível de customização, animação esperada, tempo disponível, e gera plano de implementação **mobile-first**.

**Acionar com**:
- "que biblioteca usar"
- "trocar UI"
- "migrar componentes"
- "redesign de landing/dash"
- `/reframe-gf`

## Instalação

```bash
git clone https://github.com/guilhermefriol/claude-skills-design ~/.claude/skills-tmp
cp -r ~/.claude/skills-tmp/design-gf ~/.claude/skills/
cp -r ~/.claude/skills-tmp/reframe-gf ~/.claude/skills/
rm -rf ~/.claude/skills-tmp
```

Ou em projeto específico (Claude Code):

```bash
git clone https://github.com/guilhermefriol/claude-skills-design /caminho/projeto/.claude/skills/claude-skills-design
```

Depois de instalar, as skills aparecem automaticamente na próxima sessão do Claude Code.

## Pré-requisitos

- **`design-gf`** depende da skill [`webapp-testing`](https://docs.anthropic.com/claude/skills) (Playwright). Se não tiver Playwright disponível, a skill pede para você instalar.
- **`reframe-gf`** é puramente conversacional — sem dependências.

## Stack default (adapte se necessário)

As skills foram calibradas para **Next.js 14 (App Router) + TypeScript + Tailwind 3 + Radix UI** (stack default do Friol.ai). Para outros stacks:

- Critério #7 da `design-gf` ("Idiomas Tailwind / Radix") deve ser ignorado ou adaptado
- Recomendações de `reframe-gf` continuam relevantes (cobrem React + várias toolchains)

## Filosofia

- **Mobile-first**: viewport 375 não é "responsivo polido depois" — é o ponto de partida.
- **Tap targets ≥ 44×44 px**: regra dura, não sugestão.
- **Contraste WCAG AA mínimo**: 4.5:1 corpo, 3:1 títulos grandes.
- **Sem dark patterns**: nenhuma rubrica recompensa modal abusivo, scroll-jack ou parallax pesado.
- **Estados completos**: hover, focus-visible, loading, empty, error — todos auditados.
- **Output acionável**: cada audit termina com lista de fixes, não com "considerar melhorar".

## Licença

[MIT](LICENSE) — copia, modifica, redistribui à vontade. Mantém o crédito do autor.

## Contribuir

Issues e PRs bem-vindos. Casos especialmente úteis:

- Novas categorias de heurística para `design-gf` (acessibilidade automatizada, performance via Lighthouse, motion via `prefers-reduced-motion`)
- Bibliotecas adicionais para `reframe-gf` (Mantine, Tremor, NextUI, Material Tailwind, etc.)
- Traduções da `description` para outros idiomas (hoje em PT-BR)

## Autor

[Guilherme Friol](https://github.com/guilhermefriol) — operador do [Friol.ai](https://www.friol.ai), IA soberana sobre base de conhecimento.
