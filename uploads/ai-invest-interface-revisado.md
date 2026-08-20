# PROMPT — Interface da plataforma AI Invest (Vue 3 + Vite + Tailwind + Bootstrap Icons)

> Cole este documento inteiro no Claude Design. Ele é a especificação completa: produto, stack, design system, layout, contrato de API e todas as telas.

---

## 0. MISSÃO

Construa a **interface web completa** da AI Invest — uma plataforma de **carteiras de investimento recomendadas**, revisadas mensalmente por analistas.

O backend já existe e está especificado (NestJS + Prisma + PostgreSQL, REST em `/api/v1`). **Você não constrói backend.** Você entrega o front-end inteiro: navegável, responsivo, com dados mock em fixtures e uma camada de serviços já desenhada para trocar o mock pela API real sem refatorar componente nenhum.

A interface tem **dois papéis** com áreas separadas:

- **Cliente (investidor)** — responde o questionário de perfil, recebe uma carteira recomendada, acompanha composição, movimentações do mês, rentabilidade vs. benchmarks e baixa os relatórios mensais em PDF.
- **Admin (analista)** — cadastra ativos e carteiras, executa o rebalanceamento mensal, publica versões, lança rentabilidade, gera relatórios e gerencia usuários e parâmetros.

O argumento central da marca é **credibilidade sem inflar nada**. A interface precisa parecer um **laudo assinado de casa de análise**, não um app de trading gamificado. Sem confete, sem gráfico pulsante, sem "🚀".

---

## 1. STACK

### Obrigatória

| Camada | Tecnologia | Versão | Observação |
|---|---|---|---|
| Framework | **Vue 3** | 3.4+ | Composition API, sempre `<script setup>` |
| Build | **Vite** | 5+ | |
| Roteamento | **Vue Router** | 4+ | history mode, guards por papel |
| Estado | **Pinia** | 2+ | stores: `auth`, `carteira`, `admin`, `ui` |
| Estilo | **Tailwind CSS** | 3.4 | `tailwind.config.js` mapeando os tokens da seção 3 |
| Ícones | **Bootstrap Icons** | 1.11+ | classes `bi bi-*`, sempre outline |
| HTTP | **Axios** | 1.6+ | instância única com interceptors |
| Gráficos | **Chart.js 4 + vue-chartjs 5** | | estilizados conforme §3.7 |
| Fontes | Google Fonts | | `Archivo` (500–900) + `Public Sans` (400–700) |

### Permitida se necessário

`@vueuse/core` (composables utilitários), `vee-validate` + `zod` (validação de formulário), `date-fns` (formatação de datas).

### PROIBIDA

- **Bootstrap CSS** — do Bootstrap entram **apenas os ícones**. Bootstrap CSS e Tailwind brigam (reset + utilitários sobrepostos). Nunca importe `bootstrap.css`.
- Bibliotecas de componentes prontos: Vuetify, PrimeVue, Element Plus, Naive UI, shadcn-vue, DaisyUI, Flowbite.
- Outras famílias de ícone: Material Icons, Font Awesome, Heroicons, Lucide.
- Emoji usado como ícone de interface.
- CSS-in-JS, styled-components, Sass. Tailwind + `@layer` em `src/assets/main.css` resolve tudo.

---

## 2. ENTREGÁVEL

1. Projeto Vue completo e rodando com `npm run dev`.
2. **Todas as 16 rotas principais** da seção 7 implementadas e navegáveis entre si, com fluxos secundários realizados por abas, drawers, modais e estados da própria tela.
3. Dados mock em `src/mocks/` (fixtures em JSON, com atraso simulado de 400–800ms para os estados de carregamento aparecerem de verdade).
4. Camada `src/services/` com um módulo por domínio, cada função já nomeando o endpoint real em comentário.
5. Responsivo de 360px a 1440px+.
6. Acessível: foco visível, navegação por teclado, `prefers-reduced-motion` respeitado, contraste AA.

---

## 3. DESIGN SYSTEM (obrigatório, sem desvio)

O conceito é **"documento institucional, não app fintech"**: a tela é uma folha de papel de escritório e o conteúdo é um laudo. Fundo off-white quente, tinta quase preta, **uma única cor de acento**, malhas de fio de cabelo de 1px, cantos quase retos, sombra de papel levantado.

### 3.1 Tokens — cole em `src/assets/main.css`

```css
:root{
  /* superfície */
  --paper:#faf8f4;   --paper-2:#f2efe8;
  /* tinta */
  --ink:#14181a;     --ink-soft:#4a5156;   --ink-faint:#666b70;
  /* acento (único) */
  --green:#1f7a4d;   --green-soft:rgba(31,122,77,.12);
  --amber:#b3540a;   --amber-soft:rgba(179,84,10,.12);
  /* traço */
  --line:rgba(20,24,26,.12);   --line-strong:rgba(20,24,26,.22);
  /* tipo */
  --display:'Archivo',-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  --body:'Public Sans',-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
  /* forma */
  --r-field:3px;  --r-card:6px;  --r-sheet:8px;
  --shadow-sheet:0 1px 2px rgba(20,24,26,.05),
                 0 10px 28px -14px rgba(20,24,26,.18);
  --shadow-sheet-hover:0 1px 2px rgba(20,24,26,.05),
                       0 16px 36px -16px rgba(20,24,26,.22);
  /* dados: rampa de tinta para gráficos e barras de alocação */
  --data-1:rgba(20,24,26,.88); --data-2:rgba(20,24,26,.70);
  --data-3:rgba(20,24,26,.54); --data-4:rgba(20,24,26,.40);
  --data-5:rgba(20,24,26,.28); --data-6:rgba(20,24,26,.18);
}
```

### 3.2 `tailwind.config.js`

```js
export default {
  content: ['./index.html','./src/**/*.{vue,js,ts}'],
  theme: {
    extend: {
      colors: {
        paper:'#faf8f4', paper2:'#f2efe8',
        ink:'#14181a', inkSoft:'#4a5156', inkFaint:'#666b70',
        green:'#1f7a4d', greenSoft:'rgba(31,122,77,.12)',
        amber:'#b3540a', amberSoft:'rgba(179,84,10,.12)',
        line:'rgba(20,24,26,.12)', lineStrong:'rgba(20,24,26,.22)',
      },
      fontFamily: {
        display:['Archivo','system-ui','sans-serif'],
        body:['"Public Sans"','system-ui','sans-serif'],
      },
      borderRadius: { field:'3px', card:'6px', sheet:'8px' },
      boxShadow: {
        sheet:'0 1px 2px rgba(20,24,26,.05),0 10px 28px -14px rgba(20,24,26,.18)',
        sheetHover:'0 1px 2px rgba(20,24,26,.05),0 16px 36px -16px rgba(20,24,26,.22)',
      },
      maxWidth: { app:'1200px' },
    },
  },
}
```

`body` recebe `font-body bg-paper text-ink antialiased`, `line-height: 1.6`.

### 3.3 Tipografia — escala de aplicação

Duas famílias, papéis **rígidos**: **Archivo nunca corre em texto longo; Public Sans nunca titula.**

| Papel | Especificação |
|---|---|
| Título de página (h1) | Archivo 800 · 1.75rem (28px) · lh 1.1 · ls −.01em |
| Título de seção (h2) | Archivo 700 · 1.15rem · lh 1.15 |
| Título de card (h3) | Archivo 700 · .95rem |
| Eyebrow / rótulo | Archivo 700 · .64rem · ls .08em · **UPPERCASE** · `text-inkFaint` |
| Cabeçalho de tabela | Archivo 800 · .64rem · ls .07em · UPPERCASE · `text-inkFaint` |
| Corpo | Public Sans 400 · .92rem · lh 1.6 · `text-inkSoft` |
| Corpo forte | Public Sans 600 · .92rem · `text-ink` |
| Micro / legenda | Public Sans 400 · .78rem · `text-inkFaint` |
| KPI grande | Archivo 800 · 2.4rem · lh 1 · ls −.02em · `tabular-nums` |
| Número em tabela | Archivo 700 · .88rem · `tabular-nums` · alinhado à direita |
| Botão | Archivo 700 · .88rem |

Regras fixas:
- `text-wrap: balance` em `h1,h2,h3,h4`.
- `font-variant-numeric: tabular-nums` em **todo** número que apareça em coluna (percentuais, valores, datas em tabela).
- Todo bloco de texto corrido tem largura máxima explícita: `62ch` a `68ch`.
- Ênfase em título = `<em>` com `font-style:normal; color:var(--green)`. É o **único** recurso retórico tipográfico. Use no máximo uma vez por tela.
- Nenhuma serifa em lugar nenhum, exceto as aspas decorativas `"` (Georgia, 3.2rem, cor `--line-strong`) em depoimento — que só existe na tela de login, se existir.

### 3.4 Cor — semântica fixa

| Token | Significado | Onde aparece |
|---|---|---|
| `--green` | ação positiva, confirmação, ênfase, "vivo" | botão primário, `ENTROU`, `AUMENTOU`, rentabilidade positiva, checks, `<em>`, link ativo, ring de foco, ponto pulsante do mês vigente, versão publicada |
| `--amber` | atenção, saída, reversão | `SAIU`, `REDUZIU`, rentabilidade negativa, avisos de destrutivo, badge "pendente" |
| `--ink-faint` | neutro, sem ação | `MANTER`, legendas, notas, rascunho |
| `--ink` | estrutura e autoridade | títulos, ícones, molduras, flags sólidas |

**Não crie uma segunda cor de acento.** Se precisar diferenciar mais de duas categorias, use a rampa `--data-1…--data-6` (opacidades de tinta), traço (sólido/tracejado/pontilhado) ou rótulo escrito.

**Estados de movimentação** (`carteira_itens.status_movimentacao`) — sempre com a palavra escrita em Archivo 800, .68rem, UPPERCASE, **só cor, sem fundo**, nunca dependendo de cor sozinha:

```
ENTROU    → --green   · bi-arrow-down-right
AUMENTOU  → --green   · bi-arrow-up
MANTER    → --ink-faint · bi-dash
REDUZIU   → --amber   · bi-arrow-down
SAIU      → --amber   · bi-arrow-up-right
```

**Perfis de investidor** — não invente 4 cores. Represente por um **medidor de 4 quadrados** de 8px (`--r-field`, borda 1.5px `--line-strong`), preenchidos em `--ink` conforme o nível, mais o nome escrito:

```
CONSERVADOR  ■□□□      MODERADO  ■■□□
ARROJADO     ■■■□      SOFISTICADO ■■■■
```
O perfil **do usuário logado** tem os quadrados preenchidos em `--green`.

### 3.5 Forma, superfície e divisores

| Elemento | Valor |
|---|---|
| Raio de campo (botão, input, badge, chip) | `3px` |
| Raio de card interno | `6px` |
| Raio de folha/painel | `8px` |
| Circular | **só** avatar, ponto de status e selo |
| Sombra | uma só: `--shadow-sheet`. Hover: `--shadow-sheet-hover` + borda de `--line` para `--line-strong`, transição .3s |
| Sombra colorida | proibida, exceto o hover do botão primário: `0 10px 24px -8px rgba(31,122,77,.45)` |
| Divisor padrão | `1px solid var(--line)` |
| Divisor de "corte de formulário" | `1.5px dashed var(--line-strong)` — use no cabeçalho de painel de carteira, entre resumo e detalhe, e antes de blocos de total |

**Padrão de malha (assinatura estrutural).** Toda grade de cards e toda tabela usa bordas feitas de *gap*:

```html
<div class="grid grid-cols-3 gap-px bg-line border border-line">
  <div class="bg-paper p-6">…</div>
</div>
```
As linhas *são o fundo aparecendo pelas frestas* — fio de exatamente 1px, sem dobra nas interseções. Hover da célula troca para `bg-paper2`, como linha destacada numa planilha.

**Padrão de banda.** Blocos de conteúdo alternam `--paper` / `--paper-2` com `border-top`/`border-bottom` de 1px. Nunca use onda, diagonal, blob ou divisor decorativo.

### 3.6 Componente-herói: o Painel de Carteira

É o componente mais importante do produto e aparece em 6 telas. Anatomia fixa:

```
┌──────────────────────────────────────────────────┐
│ Carteira Moderada Estratégica        ● AGOSTO 2026│  ← Archivo 700 .92rem | ponto verde pulsante + Archivo 700 .68rem UPPERCASE verde
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤  ← 1.5px dashed --line-strong
│ ALOCAÇÃO POR CLASSE                              │  ← eyebrow
│ ████████████░░░░░░░░▒▒▒▒▒▒░░░  100,00%           │  ← fita de alocação (ver abaixo)
│ Renda Fixa 45% · Ações BR 25% · FII 20% · … │
├──────────────────────────────────────────────────┤
│ COMPOSIÇÃO · 8 ativos                            │
├──────────────────────────────────────────────────┤
│ [TD] Tesouro IPCA+ 2035                          │
│      Renda Fixa            AUMENTOU        22,00%│  ← chip 34px | status | % tabular min-w 44px direita
├──────────────────────────────────────────────────┤
│ [MX] MXRF11                                      │
│      FII · Papel            MANTER         16,00%│
└──────────────────────────────────────────────────┘
```

- **Chip de ativo**: quadrado 34px, `--r-field`, borda 1.5px `--line-strong`, iniciais em Archivo 700 .62rem `--ink-soft`. **Nunca** logo de empresa, nunca imagem de terceiro.
- **Fita de alocação** (o elemento de assinatura do produto): barra horizontal de 10px de altura, `--r-field`, segmentada por classe de ativo usando `--data-1…--data-6`, sem espaçamento entre segmentos. Ao passar o mouse num segmento, ele vira `--green` e a legenda correspondente ganha peso 600. É a tradução visual da regra "a soma fecha em 100%".
- Linhas separadas por 1px, hover `bg-paper2`.
- Percentual em `tabular-nums`, `min-width:44px`, alinhado à direita — as colunas nunca dançam.

### 3.7 Visualização de dados

Chart.js configurado para parecer impresso, não interativo-neon:

| Série | Estilo |
|---|---|
| Carteira | linha sólida 2px `--green`, ponto só no último dado |
| CDI | linha **tracejada** 1.5px `--ink-faint` (`borderDash:[5,4]`) |
| Ibovespa | linha **pontilhada** 1.5px `--ink-faint` (`borderDash:[2,3]`) |

- Sem preenchimento sob a linha, sem gradiente, sem sombra no canvas.
- Grid: só linhas horizontais em `--line`, eixo Y com no máximo 5 marcações.
- Fontes do gráfico: Archivo 700 .64rem UPPERCASE nos eixos.
- Legenda customizada em HTML abaixo do gráfico (não a nativa do Chart.js), com amostra do traço + rótulo.
- Tooltip: fundo `--ink`, texto `--paper`, raio 3px, sem seta.
- Barras (distribuição de perfis, no admin): rampa `--data-*`, sem arredondamento no topo.
- **Nunca** donut 3D, gauge, sparkline colorida ou animação de entrada de barra maior que 400ms.

### 3.8 Movimento

Discreto e funcional. Sinaliza "isto é vivo e revisado", nunca entretém.

| Efeito | Parâmetros | Onde |
|---|---|---|
| Reveal | `opacity 0→1`, `translateY(14px)→0`, .5s ease | entrada de blocos na primeira renderização da rota |
| Pulso "ao vivo" | `box-shadow` expandindo até 8px, 2s | ponto verde do mês vigente / versão publicada |
| Hover de folha | sombra + borda em .3s | cards e linhas de tabela |
| Transição de rota | fade + 8px, 200ms | `<RouterView>` |
| Skeleton | shimmer linear 1.2s de `--paper-2` a `--paper` | carregamento |
| Etapa do questionário | slide horizontal 260ms `cubic-bezier(.2,.7,.2,1)` | avanço/retorno entre perguntas |

**Obrigatório:** bloco `@media (prefers-reduced-motion: reduce)` zerando pulso, reveal, shimmer, transição de rota e forçando `scroll-behavior:auto !important`.

### 3.9 Iconografia

Bootstrap Icons, **sempre outline, nunca preenchido**, monocromático. Tamanhos: 22px em card, 16px inline, 18px em botão, 14px em chip.

Vocabulário fixo:

```
Painel .................. bi-columns-gap
Minha carteira .......... bi-pie-chart
Movimentações ........... bi-arrow-left-right
Performance ............. bi-graph-up
Relatórios .............. bi-file-earmark-text
Carteiras (catálogo) .... bi-collection
Avaliação de perfil ..... bi-clipboard-check
Minha conta ............. bi-person
Ativos .................. bi-bar-chart-steps
Classes de ativos ....... bi-tags
Usuários ................ bi-people
Configurações ........... bi-sliders
Publicar ................ bi-send-check
Gerar relatório ......... bi-file-earmark-arrow-down
Download ................ bi-download
Adicionar ............... bi-plus-lg
Editar .................. bi-pencil
Inativar ................ bi-slash-circle
Buscar .................. bi-search
Filtrar ................. bi-funnel
Fechar .................. bi-x-lg
Alerta .................. bi-exclamation-triangle
Sucesso ................. bi-check-circle
Bloqueado ............... bi-shield-lock
Sem dados ............... bi-inbox
```

### 3.10 Imagem

**Imagem só entra quando é prova.** Retrato do analista responsável (círculo 160px, borda 2px `--ink`), miniatura do relatório PDF, certificação. Zero banco de imagem, zero ilustração, zero 3D, zero ícone colorido de mascote.

### 3.11 Voz da interface

- Verbo ativo e literal: "Publicar versão", nunca "Enviar". A ação mantém o **mesmo nome** do botão ao toast: botão "Publicar versão" → toast "Versão publicada".
- Nomeie pelo que a pessoa controla, não pela implementação: "Carteira de agosto", não "Versão 2026-09 do registro".
- **Erro não pede desculpa e nunca é vago.** Diga o que aconteceu e o que fazer: "A soma dos pesos está em 98,50%. Ajuste para 100,00% antes de salvar." — nunca "Ops! Algo deu errado 😕".
- Tela vazia é convite à ação, não lamento: "Nenhum relatório publicado ainda. O primeiro sai no fechamento de agosto."
- Sentence case em tudo, exceto eyebrows e rótulos de tabela (UPPERCASE).
- **Aviso legal é componente de primeira classe**, não letra miúda escondida: caixa `bg-paper2`, borda `--line-strong`, ícone `bi-shield-check`, texto .84rem, largura máx 680px. Aparece no resultado do suitability, na tela da carteira e no rodapé de todo relatório. Texto base: *"Carteira recomendada com base no seu perfil declarado. Não constitui oferta ou garantia de rentabilidade. Rentabilidade passada não garante resultados futuros."*

---

## 4. ESTRUTURA DE LAYOUT

### 4.1 Três shells

**`AuthShell`** — telas públicas. Coluna única centralizada, máx 420px, sobre `--paper`. Logo no topo (26px), folha branca com `--shadow-sheet` e `--r-sheet` contendo o formulário. Lado direito em ≥1024px: painel `--paper-2` com uma prova institucional (um Painel de Carteira estático desfocado no conteúdo + aviso legal). Sem carrossel, sem depoimento rotativo.

**`AppShell`** — área logada (cliente e admin usam o mesmo shell, mudam os itens de navegação).

```
┌────────────┬─────────────────────────────────────────────────────┐
│            │  TOPBAR 60px · border-bottom 1px --line             │
│  SIDEBAR   │  [breadcrumb/título]        [seletor mês] [avatar ▾]│
│  248px     ├─────────────────────────────────────────────────────┤
│  bg-paper2 │                                                     │
│  border-r  │   CONTEÚDO · max-w 1200px · px-24 · py-32           │
│  1px       │                                                     │
│            │   ┌ eyebrow ─────────────────────────────┐          │
│  [logo]    │   │ H1 da página                          │         │
│            │   │ lead .92rem inkSoft máx 62ch          │         │
│  NAV       │   └───────────────────────────────────────┘         │
│  · item    │                                                     │
│  · item    │   [blocos em malha de 1px]                          │
│  ─────     │                                                     │
│  PERFIL    │                                                     │
│  ■■□□      │                                                     │
│  Moderado  │                                                     │
└────────────┴─────────────────────────────────────────────────────┘
```

- **Sidebar**: 248px fixa, `bg-paper2`, `border-right 1px --line`. Logo com 26px no topo (padding 22px). Itens de nav: Public Sans 500 .88rem `--ink-soft`, ícone 18px, `padding 10px 14px`, `--r-field`. **Ativo**: peso 600, `text-ink`, `bg-paper` e uma **barra vertical verde de 2px** encostada na borda esquerda do item. Hover: `bg-paper`. Grupos separados por rótulo eyebrow + 1px `--line`.
- Rodapé da sidebar (só cliente): cartão compacto com o medidor de perfil (§3.4) e link "Refazer avaliação".
- **Topbar**: 60px, `bg-paper`, `border-bottom 1px --line`. Esquerda: título curto da rota. Direita: **seletor de competência** (`MesReferenciaSelect`, formato "Agosto 2026", só nas rotas com histórico) e menu do usuário (avatar circular 32px com iniciais, dropdown: Minha conta / Sair).
- Ao rolar, a topbar ganha sombra de 1px (mesmo comportamento `.scrolled` da landing).
- **Conteúdo**: `max-width:1200px`, `padding: 32px 24px`. Ritmo vertical entre blocos: 32px; entre seções maiores: 48px.

**`FullBleedShell`** — questionário de suitability e telas de erro. Sem sidebar, topbar minimalista (logo + "Sair"), conteúdo centralizado máx 720px. O questionário precisa de foco total.

### 4.2 Breakpoints

| Faixa | Comportamento |
|---|---|
| ≥1280px | layout pleno, grids de 3–4 colunas |
| 1024–1279px | grids caem para 2 colunas; sidebar mantém 248px |
| 768–1023px | sidebar vira **rail de 64px** (só ícones + tooltip); grids em 2 colunas |
| ≤767px | sidebar vira **drawer** entrando da esquerda: `min(82vw,300px)`, `cubic-bezier(.2,.7,.2,1)` .35s, scrim `rgba(20,24,26,.35)`, `overflow:hidden` no body. Botão hambúrguer 40px na topbar. Grids em 1 coluna. **Tabelas viram lista de cards** (nunca scroll horizontal em tabela de dados críticos) |

### 4.3 Navegação por papel

A navegação principal deve representar **domínios e tarefas recorrentes**, não cada ação disponível no sistema. Uma ação que apenas cria, edita, confirma, detalha ou muda o estado de um registro deve permanecer contextual à tela que apresenta esse registro.

**Cliente**
```
PRINCIPAL     Painel · Minha carteira
DOCUMENTOS    Relatórios
DESCOBRIR     Carteiras
CONTA         Minha conta
```

Dentro de **Minha carteira**, use abas: **Composição · Movimentações · Performance**. Essas abas compartilham competência, contexto da carteira e dados de performance; não devem virar itens independentes da sidebar.

Dentro de **Carteiras**, a composição detalhada de uma carteira do catálogo abre em **drawer largo** ou painel sobreposto, preservando o contexto do catálogo. Só promova o detalhe a rota quando houver necessidade real de link profundo ou conteúdo operacional próprio.

**Admin**
```
GESTÃO        Painel · Carteiras · Ativos · Usuários
SISTEMA       Configurações
```

**Carteiras** possui uma tela de domínio com abas: **Composição · Versões · Rentabilidade · Relatórios**. Criar/editar carteira usa drawer. O rebalanceamento de uma versão rascunho é um **modo de edição da aba Composição**, não uma nova entrada de navegação. A revisão e publicação são um **estado de revisão da própria versão**, com prévia e modal de confirmação.

**Ativos** concentra também a informação de **Classes de ativos**. A tabela principal pode ser filtrada por classe e uma área lateral/expansível mostra descrição e estatísticas da classe. Como o contrato atual de classes é somente leitura, não há justificativa para uma tela independente.

**Usuários** apresenta lista, filtros e edição. O histórico de suitability de um usuário abre em **drawer de detalhe**, sem uma rota própria.

**Princípio geral:** uma rota deve representar um **contexto de trabalho**. Modal representa confirmação ou ação curta; drawer representa criar/editar/detalhar sem perder contexto; aba representa subdomínios fortemente relacionados; modo de tela representa tarefas complexas que precisam de espaço, mas continuam pertencendo ao mesmo domínio.

Um admin também pode ver a área de cliente; ofereça um alternador discreto no menu do usuário ("Ver como investidor").

---

## 5. CONTRATO COM A API

Base URL: `/api/v1`. Toda rota exige sessão válida, exceto `/auth/*` e `/health`.

**Autenticação.** JWT em cookie HttpOnly ou header `Authorization: Bearer <jwt>`. Interceptor do axios: injeta o token, e em `401` limpa a store `auth` e redireciona para `/login` preservando a rota de origem em `?redirect=`.

**Formato de erro padrão** — a UI precisa saber ler os três níveis:

```json
{ "error": {
    "code": "VALIDATION_ERROR",
    "message": "Descrição legível",
    "fields": { "campo": "Motivo da falha" } } }
```

| HTTP | Tratamento na interface |
|---|---|
| 400 | erro por campo, usando `fields` — mensagem abaixo do input, borda `--amber`, `aria-invalid` |
| 401 | logout silencioso + redirect para login |
| 403 | tela/estado "Acesso restrito" com `bi-shield-lock`, sem expor o que existe do outro lado |
| 404 | estado vazio da própria tela, não página de erro global (exceto rota inexistente) |
| 409 | toast âmbar com a mensagem do backend (ex.: ticker duplicado, versão já publicada no mês) |
| 422 | **regra de negócio** — caixa de alerta inline persistente, não toast. Ex.: soma de pesos ≠ 100%, usuário sem suitability |
| 5xx / rede | estado de erro com botão "Tentar de novo" |

**Formatos.** Datas `YYYY-MM-DD`; competência mensal `YYYY-MM`; timestamps ISO 8601 UTC. Valores e percentuais são **number** na API (`15000.50`, `12.5` = 12,5%) e são formatados só na apresentação com `Intl.NumberFormat('pt-BR')`:

```js
// pt-BR: R$ 15.000,50 · 12,50% · 1,85 p.p. · Agosto 2026
fmtMoeda(v)   // style:'currency', currency:'BRL'
fmtPct(v)     // minimumFractionDigits:2, sufixo ' %'
fmtPctSinal(v)// prefixo '+' quando > 0, cor verde/âmbar
fmtComp(s)    // '2026-08' → 'Agosto 2026'
```

**Paginação.** Query `page` (1-based, default 1) e `pageSize` (default 10, máx 100). Resposta: `{ items, total, page, pageSize }`. O componente `Paginacao` sincroniza com a query string da rota.

**Competência.** Endpoints com histórico aceitam `?mesReferencia=YYYY-MM` (default: mês corrente). O `MesReferenciaSelect` da topbar controla esse parâmetro e persiste na URL.

**Regras de negócio que a UI precisa refletir visualmente:**

1. A soma dos pesos de uma versão de carteira fecha em **exatamente 100,00%** — salvar fica bloqueado enquanto não fechar.
2. Uma versão **publicada é imutável** — a tela inteira entra em modo somente leitura com selo "Publicada".
3. Não existe mais de uma versão publicada por carteira no mesmo `mesReferencia`.
4. Cliente sem suitability concluído recebe 422 nas rotas de carteira — a interface intercepta **antes** e redireciona para a avaliação.
5. O último admin ativo não pode ser inativado nem rebaixado (409).
6. `tickerCodigo` é único (409).
7. Inativação de ativo é *soft delete*: o histórico em carteiras passadas continua visível.
8. Cliente só baixa relatórios do período em que esteve vinculado à carteira.

---

## 6. MAPA DE ROTAS E HIERARQUIA DE INTERAÇÃO

O sistema deve possuir **16 rotas principais**, e não uma rota para cada operação. Fluxos secundários ficam explicitamente classificados como aba, drawer, modal ou modo de edição.

| # | Rota | Papel | Shell | Contexto |
|---|---|---|---|---|
| P1 | `/login` | público | Auth | Entrar |
| P2 | `/criar-conta` | público | Auth | Criar conta |
| C1 | `/avaliacao` | cliente | FullBleed | Questionário + resultado do perfil |
| C2 | `/painel` | cliente | App | Painel do investidor |
| C3 | `/minha-carteira` | cliente | App | Composição + Movimentações + Performance (abas) |
| C4 | `/relatorios` | cliente | App | Arquivo de relatórios mensais |
| C5 | `/carteiras` | cliente | App | Catálogo; detalhe abre em drawer |
| C6 | `/conta` | cliente | App | Dados + perfil + histórico |
| A1 | `/admin` | admin | App | Painel e checklist de fechamento |
| A2 | `/admin/carteiras` | admin | App | Catálogo de carteiras; criar/editar em drawer |
| A3 | `/admin/carteiras/:id` | admin | App | Composição + Versões + Rentabilidade + Relatórios |
| A4 | `/admin/ativos` | admin | App | Ativos + contexto de classes |
| A5 | `/admin/usuarios` | admin | App | Usuários; detalhe/histórico em drawer |
| A6 | `/admin/configuracoes` | admin | App | Parâmetros de suitability |
| S1 | `/403` | — | FullBleed | Acesso restrito |
| S2 | `/:pathMatch(.*)*` | — | FullBleed | Página não encontrada |

### 6.1 O que não vira rota

| Funcionalidade | Tratamento | Motivo
|---|---|---|
| Resultado da avaliação | Estado final de `/avaliacao` | Faz parte do mesmo fluxo iniciado pelo questionário. |
| Movimentações | Aba de `/minha-carteira` | Mesmo contexto de carteira e competência. |
| Performance | Aba de `/minha-carteira` | Mesmo contexto de carteira e mesmos filtros temporais. |
| Detalhe de carteira do catálogo | Drawer de `/carteiras` | Consulta rápida, sem perder o catálogo. |
| Criar/editar carteira admin | Drawer de `/admin/carteiras` | CRUD curto e contextual. |
| Rebalancear versão | Modo de edição de `/admin/carteiras/:id` | É trabalho operacional da carteira, não um domínio novo. |
| Revisar/publicar versão | Estado de revisão de `/admin/carteiras/:id` + modal | A revisão precisa de espaço, mas continua dentro de Versões. |
| Lançar rentabilidade | Drawer ou painel contextual na aba Rentabilidade | Formulário curto, com histórico visível ao fundo. |
| Gerar relatório | Modal de parâmetros + progresso inline na aba Relatórios | A tarefa não exige uma tela inteira. |
| Classes de ativos | Filtro/área contextual em `/admin/ativos` | Contrato atual é somente leitura e o domínio é estreito. |
| Detalhe/histórico de usuário | Drawer de `/admin/usuarios` | Consulta contextual a partir de uma linha da tabela. |
| Confirmações destrutivas/publicação | Modal | Exigem decisão, não navegação. |

### 6.2 URL, estado e deep-link

O fato de uma funcionalidade estar em uma aba, drawer ou modo de edição **não impede deep-link quando houver valor operacional**. Use query/hash apenas quando for útil reabrir o contexto, por exemplo:

```text
/admin/carteiras/42?aba=versoes
/admin/carteiras/42?aba=composicao&modo=editar
/admin/carteiras/42?aba=rentabilidade&mesReferencia=2026-08
/admin/usuarios?usuario=184
/carteiras?carteira=42
/minha-carteira?aba=performance&periodo=12m
```

A URL deve refletir o **contexto aberto**, não criar uma nova página apenas para tornar a ação endereçável.

### 6.3 Guards

`requiresAuth` → `/login`. `requiresRole:'admin'` → `/403`. `requiresSuitability` em `/painel`, `/minha-carteira` e `/relatorios` → `/avaliacao` quando `suitabilityRealizado === false`. O catálogo `/carteiras` e `/conta` continuam acessíveis ao cliente autenticado mesmo antes da avaliação. A raiz `/` redireciona por papel: cliente → `/painel`, admin → `/admin`.

---

## 7. TELAS E FLUXOS

> Regra desta seção: **rota = contexto de trabalho**. Criação, edição curta, confirmação e detalhe contextual devem acontecer dentro da rota por modal/drawer. Abas e modos de edição podem ter estado próprio na URL sem serem novas telas de navegação.

### P1 · Entrar — `/login`

- **Endpoint:** `POST /auth/login` `{ email, senha }`
- **Layout:** permanece como especificado originalmente.
- **Interações:** "Esqueci minha senha" abre modal informativo; não criar tela de recuperação enquanto o endpoint não existir.

### P2 · Criar conta — `/criar-conta`

- **Endpoint:** `POST /auth/register` `{ nome, email, senha }` → 201
- **Layout:** permanece como especificado originalmente.
- **Sucesso:** login automático → `/avaliacao`.

### C1 · Avaliação de perfil — `/avaliacao`

Esta rota contém **dois estados de tela do mesmo fluxo**: questionário e resultado. Não criar `/avaliacao/resultado` como rota de navegação.

**Estado A — Questionário**
- `GET /suitability/perguntas` · `POST /suitability/avaliar`
- Uma pergunta por vez, barra de progresso, teclado, avanço automático e modal ao sair no meio, exatamente conforme o design original.

**Estado B — Resultado**
- Usa a resposta 201 da avaliação. Exibe perfil, pontuação, Painel de Carteira recomendado, aviso legal e ações.
- "Ir para o painel" → `/painel`.
- "Refazer avaliação" reinicia o estado do questionário na mesma rota.
- Se o perfil mudou, exibir a linha contextual de mudança antes do título.

**Decisão de arquitetura:** resultado não merece uma rota própria porque não é um novo contexto de trabalho. É o estado natural de conclusão do fluxo iniciado na mesma página.

### C2 · Painel do investidor — `/painel`

- **Endpoint:** `GET /dashboard/investidor`.
- Manter a composição do painel original: KPIs, resumo da carteira, resumo das movimentações e último relatório.
- As chamadas "Ver carteira completa", "Ver detalhes" e "Baixar PDF" apontam para o contexto correspondente, sem criar páginas intermediárias.
- O dashboard é a visão executiva; não duplicar nele o detalhamento que existe em `/minha-carteira`.

### C3 · Minha carteira — `/minha-carteira`

Esta é a **tela central da experiência do cliente** e recebe três abas: **Composição · Movimentações · Performance**. Todas usam o mesmo contexto de carteira e competência.

#### Aba Composição
- **Endpoints:** `GET /auth/me` + `GET /carteiras/:id`.
- Painel de Carteira completo, alocação por classe, tabela de composição, justificativa expansível, aviso legal.
- Ações: "Baixar relatório do mês" e navegação por aba para "Movimentações".

#### Aba Movimentações
- **Endpoint:** `GET /carteiras/:id/movimentacoes?mesReferencia=YYYY-MM`.
- Preservar os quatro agrupamentos Entradas · Saídas · Alterações de peso · Mantidos.
- A competência continua controlada pela topbar, sem uma rota específica.

#### Aba Performance
- **Endpoint:** `GET /minha-carteira/performance`.
- KPIs + gráfico Carteira/CDI/Ibov + seletor 3M/6M/12M/Máx + tabela mensal.
- O período pode persistir como query: `?aba=performance&periodo=12m`.

**Por que agrupar:** são três perspectivas do mesmo objeto "minha carteira". Separá-las na sidebar cria navegação redundante, força o usuário a reconstruir contexto e transforma filtros comuns em estado espalhado.

### C4 · Relatórios mensais — `/relatorios`

- **Endpoints:** `GET /relatorios/meus-relatorios?page=&pageSize=` · `GET /relatorios/:id/download`.
- Manter a lista agrupada por ano, paginação, estados de download e estado vazio.
- O relatório mais recente continua aparecendo também como resumo no painel, mas a biblioteca completa permanece em sua própria rota porque representa um acervo documental, não uma ação curta.

### C5 · Carteiras — `/carteiras`

A tela é o catálogo. O **detalhe da carteira não é uma segunda tela de navegação**.

- **Endpoint:** `GET /carteiras?perfil=`.
- Manter filtros e cards.
- "Ver composição" abre **drawer largo** com o Painel de Carteira completo, descrição e banner quando não for a carteira recomendada para o usuário.
- O drawer pode possuir a query `?carteira=:id` para deep-link.
- Fechar o drawer devolve o usuário exatamente ao filtro/posição anterior do catálogo.

### C6 · Minha conta — `/conta`

Uma única tela para:

1. **Dados** — nome, e-mail, cadastro e orientação de suporte.
2. **Perfil de investidor** — medidor, perfil atual, data da avaliação e "Refazer avaliação".
3. **Histórico de avaliações** — tabela de data, pontuação, perfil e carteira.

"Refazer avaliação" permanece como modal de confirmação antes de retornar ao estado do questionário em `/avaliacao`. Não criar tela separada para edição de perfil porque o perfil é resultado de uma avaliação, não um campo livre de cadastro.

---

### A1 · Painel administrativo — `/admin`

- **Endpoint:** `GET /dashboard/admin`.
- Manter KPIs, distribuição por perfil e checklist de fechamento.
- O checklist não deve navegar para telas distintas de cada etapa. Ele aponta para a aba/estado exato que resolve a pendência, por exemplo `Carteiras → Versões`, `Carteiras → Rentabilidade` ou `Carteiras → Relatórios`.
- O fechamento mensal passa a ser uma **orquestração das telas de domínio existentes**, e não um conjunto paralelo de páginas.

### A2 · Carteiras — `/admin/carteiras`

- **Endpoints:** `GET /carteiras?perfil=` · `POST /carteiras` · `PUT /carteiras/:id`.
- Manter tabela, filtros/status e alerta de perfis sem carteira ativa.
- **Nova carteira** → `BaseDrawer` de 420px.
- **Editar carteira** → o mesmo drawer, preenchido.
- **Inativar** → modal de confirmação.
- Clique na linha/nome → `/admin/carteiras/:id`.

Não criar páginas "Nova carteira" ou "Editar carteira". São operações CRUD curtas e contextuais.

### A3 · Detalhe da carteira — `/admin/carteiras/:id`

Esta passa a ser o **workspace administrativo da carteira**. O cabeçalho mostra nome, perfil-alvo, investidores vinculados e competência.

Abas:

#### Aba 1 — Composição
- Painel de Carteira da versão vigente.
- Botão "Criar versão" ativa o **modo de edição de rebalanceamento dentro da mesma rota**: `?aba=composicao&modo=editar`.
- O editor mantém a BarraSoma100, tabela de pesos, justificativas, adicionar ativo e autosave.
- "Salvar rascunho" mantém o usuário no modo de edição.
- "Salvar e revisar" muda para o estado de revisão da versão, ainda dentro da mesma rota.

#### Aba 2 — Versões
- Tabela de competências, status, ativos e data de publicação.
- Clicar em uma versão abre sua revisão na própria área da carteira.
- Rascunho: ação "Editar" ativa `modo=editar`.
- Publicada: somente leitura, com selo de publicação.

#### Estado de revisão/publicação
- Exibir o **exato Painel de Carteira** que o investidor verá, resumo de movimentações e fita de alocação.
- Barra fixa com "Voltar e editar" e "Publicar versão".
- "Publicar versão" abre modal irreversível com impacto em número de investidores.
- Após publicar, permanecer no contexto da versão, agora em somente leitura.

#### Aba 3 — Rentabilidade
- Histórico mensal em tabela.
- "Lançar rentabilidade" abre **drawer/modal largo** com os quatro campos numéricos e prévia do `% do CDI`.
- Após salvar, atualizar a tabela sem navegar para outra rota.
- `?aba=rentabilidade&mesReferencia=2026-08` pode abrir diretamente o contexto do mês.

#### Aba 4 — Relatórios
- Uma linha por relatório/competência.
- "Gerar relatório" abre modal de parâmetros se houver mais de uma opção; quando houver apenas carteira + competência, a ação pode abrir confirmação simples.
- Progresso e resultado aparecem **inline na linha**.
- "Gerar todos" usa modal de confirmação e depois atualiza o checklist.

**Decisão de arquitetura:** Rebalanceamento, revisão, rentabilidade e relatório continuam sendo fluxos importantes, mas não são domínios independentes. Todos pertencem ao mesmo objeto de trabalho: a carteira.

### A4 · Ativos — `/admin/ativos`

- **Endpoints:** `GET /ativos?...` · `POST /ativos` · `PUT /ativos/:id` · `PATCH /ativos/:id/status`.
- Manter filtros e tabela.
- Criar/editar → drawer de 420px.
- Inativar → modal.
- **Classes de ativos não são mais uma tela.**
  - Filtro "Classe" continua na barra principal.
  - A área abaixo da tabela pode mostrar um resumo da classe selecionada: descrição, total de ativos e participação média.
  - Se nenhuma classe estiver selecionada, o resumo pode ficar recolhido.
  - Como `GET /classes-ativos` é somente leitura no contrato atual, não existe fluxo operacional que justifique uma rota exclusiva.

### A5 · Usuários — `/admin/usuarios`

- **Endpoints:** `GET /usuarios?...` · `PATCH /usuarios/:id` · `GET /usuarios/:id/historico-suitability`.
- Manter busca, filtros e tabela.
- Editar ativo/papel → drawer.
- Inativar → modal com consequência das sessões ativas.
- Clicar no usuário → **drawer de detalhe** contendo dados, medidor e histórico de suitability em linha do tempo.
- O drawer aceita `?usuario=:id` para deep-link, mas `/admin/usuarios/:id` deixa de existir como rota principal.

### A6 · Configurações — `/admin/configuracoes`

- **Endpoints:** `GET /configuracoes/suitability` · `PUT /configuracoes/suitability`.
- Permanece uma tela própria porque configurações têm caráter sistêmico, baixo uso e regras próprias de validação.
- Manter as quatro faixas, régua visual, validação de lacunas/sobreposição e nota sobre efeito apenas em avaliações futuras.

---

### S1 · Acesso restrito — `/403`

Permanece como estado sistêmico independente. Não revelar o conteúdo protegido.

### S2 · Página não encontrada

Permanece como estado sistêmico independente.

---

## 8. BIBLIOTECA DE COMPONENTES

Crie estes componentes reutilizáveis (nomes exatos):

```
layout/     AppShell · AuthShell · FullBleedShell · Sidebar · Topbar · UserMenu · MesReferenciaSelect

base/       BaseButton (variantes: primary | ghost | quiet | danger; tamanhos: sm | md | lg; prop icon)
            BaseInput · BaseSelect · BaseTextarea · BaseSwitch · BaseRadioCard · BaseCheckbox
            BaseModal · BaseDrawer · BaseTooltip · BaseTabs · BaseBadge · BaseChip

dados/      Sheet (folha: bg-paper, border-line, r-sheet, shadow-sheet)
            HairlineGrid (malha gap-px, prop cols responsivas)
            DataTable (cabeçalho eyebrow, linhas 1px, hover paper2, slot por coluna,
                       vira lista de cards abaixo de 768px)
            Paginacao · EstadoVazio · EstadoErro · Skeleton

dominio/    PainelCarteira · FitaAlocacao · LinhaAtivo · ChipAtivo
            MedidorPerfil · StatusMovimentacao · ValorPercentual (sinal + cor + tabular)
            KpiCard · GraficoPerformance · BarraSoma100 · AvisoLegal · SeloLaudo
            ChecklistFechamento · LinhaDoTempoSuitability

feedback/   ToastHost (empilha no canto inferior direito, 4s, variantes success | warn | info)
            AlertaInline (variantes green | amber | neutral, com slot de ação)
```

**Regras dos componentes:**
- `BaseButton` primário: `bg-green text-paper`, hover sobe 1px + sombra verde; fantasma: borda `--ink` que **inverte** no hover (fundo tinta, texto papel); a seta interna desliza 3px no hover.
- `DataTable` nunca rola horizontalmente em mobile — reconfigura para cards empilhados com rótulo à esquerda e valor à direita.
- `EstadoVazio` recebe ícone, título e ação. Nunca ilustração.
- Toast é para confirmação de ação (200/201). **Regra de negócio (422) e conflito de estado que exige decisão nunca viram toast** — viram `AlertaInline` persistente.

---

## 9. PADRÕES TRANSVERSAIS

**Formulários.** Rótulo acima (Archivo 700 .72rem UPPERCASE ls .06em `--ink-faint`), input com borda 1px `--line`, `--r-field`, altura 42px, `bg-paper`. Foco: borda `--green` + `outline: 2px solid var(--green); outline-offset: 3px`. Erro: borda `--amber` + mensagem .78rem âmbar abaixo + `aria-invalid="true"` + `aria-describedby`. Texto de ajuda em `--ink-faint` .78rem. Nunca use placeholder como rótulo.

**Carregamento.** Skeleton com a forma real do conteúdo (mesma malha, mesmas alturas), shimmer 1.2s. Nunca spinner de página inteira, exceto no boot da aplicação. Botão em ação: spinner 14px + verbo no gerúndio, largura travada para não pular.

**Foco e teclado.** `:focus-visible` global: `outline: 2px solid var(--green); outline-offset: 3px`. Modais e drawers com focus trap, `Esc` fecha, foco retorna ao gatilho. Tabelas navegáveis por `Tab` nas ações.

**Seleção de texto.** `::selection { background: var(--green-soft); color: var(--ink); }`

**Persistência de filtros.** Busca, filtros, página e competência vivem na query string — recarregar a página mantém o estado.

**Confirmação destrutiva.** Modal com título em pergunta, consequência explícita em números ("240 investidores"), botão primário com o mesmo verbo da ação. Nunca "Tem certeza?" sozinho.

---

## 10. ESTRUTURA DE PASTAS

```
src/
  assets/main.css            tokens, @layer base/components, prefers-reduced-motion
  router/index.js            rotas + guards (auth, role, suitability)
  stores/                    auth.js · carteira.js · admin.js · ui.js
  services/                  http.js (axios + interceptors)
                             auth.service.js · suitability.service.js
                             carteiras.service.js · ativos.service.js
                             performance.service.js · relatorios.service.js
                             dashboard.service.js · usuarios.service.js
                             configuracoes.service.js
  mocks/                     usuarios.json · perguntas.json · carteiras.json
                             versoes.json · movimentacoes.json · performance.json
                             relatorios.json · dashboard.json
  composables/               useFormato.js (Intl pt-BR) · useApiError.js
                             usePaginacao.js · useCompetencia.js
  components/                base/ dados/ dominio/ feedback/ layout/
  views/                     cliente/ admin/ auth/ sistema/
                                # estados internos de abas, drawers e modos de edição não precisam de view própria
```

**Dados mock — use exatamente estes valores** (vêm dos exemplos do backend, mantêm a demonstração coerente):

- Usuária cliente: Ana Paula Silva · `ana.silva@email.com` · perfil MODERADO · carteira "Carteira Moderada Estratégica".
- Competência vigente: `2026-08`. Próxima em edição: `2026-09`.
- Performance de agosto: carteira +1,85% · CDI +0,87% · Ibov +2,10% · acumulado no ano +8,42% (CDI +6,80%) · 212,6% do CDI.
- Composição de agosto: Tesouro IPCA+ 2035 (Renda Fixa, 30%, MANTER), VALE3 (Ações BR, 20%, MANTER), BBDC4 (Ações BR, 30%, SAIU em setembro), MXRF11 (FII, 20%, MANTER); em setembro entra ITUB4 (40%) e o Tesouro sobe para 40%.
- Admin: 240 investidores · 60 conservadores, 110 moderados, 55 arrojados, 15 sofisticados · 4 carteiras ativas.
- Relatório: "Relatório de Performance — Agosto/2026", gerado em 01/09/2026, 471 KB.

---

## 11. CHECKLIST DE ACEITE

- [ ] Existem **16 rotas principais**, conforme o mapa da seção 6.
- [ ] Não existe uma rota exclusiva para criar/editar um registro quando a operação cabe em drawer.
- [ ] Não existe uma rota exclusiva para confirmação, inativação ou publicação quando a ação cabe em modal.
- [ ] O resultado da suitability é estado de `/avaliacao`, não rota separada.
- [ ] `/minha-carteira` possui abas Composição · Movimentações · Performance.
- [ ] `/carteiras` abre o detalhe em drawer e preserva filtros/contexto.
- [ ] `/admin/carteiras/:id` concentra Composição · Versões · Rentabilidade · Relatórios.
- [ ] O rebalanceamento é modo de edição da carteira, com soma de 100,00%, autosave e justificativas.
- [ ] Revisão/publicação acontece no contexto da versão e usa modal para a confirmação irreversível.
- [ ] Lançamento de rentabilidade não cria rota; usa drawer/modal e atualiza o histórico na própria aba.
- [ ] Geração de relatórios acontece na aba Relatórios, com progresso inline.
- [ ] Classes de ativos estão integradas ao contexto de Ativos e não possuem rota própria.
- [ ] Detalhe e histórico de usuário abrem em drawer a partir de Usuários.
- [ ] Nenhum arquivo importa Bootstrap CSS; só `bootstrap-icons`.
- [ ] Todos os tokens vêm do `tailwind.config.js` — zero hex solto em componente.
- [ ] Archivo só em título, botão, rótulo e número; Public Sans só em texto corrido.
- [ ] Existe exatamente uma cor de acento. Categorias extras usam a rampa `--data-*` ou traço.
- [ ] Todo número em coluna usa `tabular-nums` e alinha à direita.
- [ ] O editor de rebalanceamento bloqueia o salvamento fora de 100,00% e mostra a diferença.
- [ ] Versão publicada renderiza como texto, não como campo desabilitado.
- [ ] Status de movimentação sempre traz a palavra escrita, nunca só a cor.
- [ ] `prefers-reduced-motion` desliga pulso, reveal, shimmer e transição de rota.
- [ ] Foco visível em todo elemento interativo; modais e drawers têm focus trap e `Esc`.
- [ ] Tabelas viram cards abaixo de 768px, sem scroll horizontal.
- [ ] Aviso legal presente no resultado do suitability, na carteira e no rodapé.
- [ ] Erros dizem o que aconteceu e o que fazer; nenhum "Ops!", nenhum emoji.
- [ ] Estados vazios, de carregamento e de erro existem em todas as telas de lista.


## 12. PROIBIÇÕES

Gradiente colorido de preenchimento · glassmorphism, blur de vidro, fundo translúcido · dark mode · raio maior que 8px em superfície · sombra colorida (exceto hover do botão primário) · segunda cor de acento · ícone preenchido ou multicolorido · Public Sans em título ou Archivo em parágrafo · imagem decorativa ou de banco de imagens · aviso legal escondido abaixo de .74rem · confete, badge de conquista, contador animado de dinheiro, gráfico com preenchimento neon · qualquer copy que prometa rentabilidade.