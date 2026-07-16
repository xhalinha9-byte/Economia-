# Design Brainstorm — Economia App

## Abordagens Estilísticas

### 1. "Carteira Elegante" — Soft Neumorphism
**Intro**: Design baseado em neumorfismo suave com tons de verde-musgo e creme, criando a sensação de uma carteira premium. Foco em profundidade sutil e sombras suaves.
**Probability**: 0.06

### 2. "Glass Ledger" — Glassmorphism Minimalista
**Intro**: Interface com painéis de vidro fosco sobre fundos gradiente verde-azulado, transmitindo transparência financeira e modernidade. Tipografia limpa e espaçamento generoso.
**Probability**: 0.08

### 3. "Mint Modern" — Design Neo-Brutalista Suave
**Intro**: Layout com bordas definidas, cores mint e tons de cinza, com micro-interações precisas. Equilibra personalidade com funcionalidade, inspirado em dashboards fintech premium.
**Probability**: 0.04

---

## Abordagem Escolhida: "Glass Ledger" — Glassmorphism Minimalista

### Design Movement
Inspirado no movimento Glassmorphism contemporâneo, combinado com princípios de design de dashboards financeiros (tipo Monzo, Nubank). Transmite transparência, confiança e modernidade.

### Core Principles
1. **Transparência visual** — Painéis com blur e opacidade que sugerem camadas de informação
2. **Hierarquia clara** — Números grandes, rótulos sutis, gráficos como protagonistas
3. **Interatividade fluida** — Transições suaves entre seções, micro-animações em interações
4. **Dados primeiro** — O layout prioriza a visualização dos números, não o chrome da interface

### Color Philosophy
- **Primário**: Verde-esmeralda (#10B981) — representa crescimento, dinheiro, positividade
- **Secundário**: Slate escuro (#1E293B) — profundidade, seriedade financeira
- **Fundo**: Gradiente suave de slate-900 para slate-800 — ambiente escuro premium
- **Acento**: Teal (#14B8A6) — progresso, evolução positiva
- **Alerta**: Coral suave (#F87171) — gastos, débitos
- **Emotional intent**: A paleta escura com acentos verdes transmite controle, calma e crescimento financeiro

### Layout Paradigm
Layout de dashboard com sidebar lateral fixa (colapsável em mobile), área principal dividida em cards modulares. Sem layout centralizado — uso de grid assimétrico com destaque para o saldo e gráficos.

### Signature Elements
1. **Cards com blur** — background: rgba(255,255,255,0.05) + backdrop-blur-lg + border sutil
2. **Glow sutil nos valores** — textos de saldo com sombra colorida verde
3. **Linhas de progresso orgânicas** — barras de progresso com gradiente e glow

### Interaction Philosophy
Cada interação deve ser instantânea mas com feedback visual sutil. Hover em cards revela elevação. Botões de ação têm scale sutil. Novas transações entram com fade+slide.

### Animation
- Entrada de cards: fade + translateY 12px, 300ms, ease-out custom
- Hover cards: translateY -2px + shadow elevation, 200ms
- Gráficos: animação de crescimento das barras/linhas ao entrar na viewport
- Novos registros: slide-in da direita, 250ms
- Botões: scale(0.97) no active, 160ms ease-out

### Typography System
- **Display**: DM Sans Bold para títulos e números grandes
- **Body**: DM Sans Regular/Medium para texto de corpo
- **Mono**: JetBrains Mono para valores monetários
- Hierarquia: 48px para saldo principal, 20px para subtítulos, 14px para rótulos, 12px para metadados

### Brand Essence
**"Economia" — Uma app moderna para quem quer ver seu dinheiro crescer, não apenas sobreviver.**
Personalidade: Transparente, Determinado, Sofisticado

### Brand Voice
- Headlines: Diretas, motivadoras, sem floreios. "Seu dinheiro trabalhando por você."
- CTAs: Ação clara. "Registrar gasto", "Adicionar receita", "Ver evolução"
- Microcopy: "Saldo acumulado", "Progresso da meta", "Este mês"
- Exemplos: "Você economizou R$ 847 este mês." / "Faltam R$ 1.200 para sua meta."

### Wordmark & Logo
Símbolo gráfico: Um "E" estilizado formado por três linhas crescentes (como barras de gráfico ascendentes), em verde esmeralda. Sem texto no logo principal.

### Signature Brand Color
**Esmeralda #10B981** — cor própria, inconfundível, usada em botões primários, indicadores de progresso e destaques de saldo positivo.
