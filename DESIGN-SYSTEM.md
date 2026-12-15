# KAZA Imóveis: design system

As regras de interface do site. Todos os tokens ficam em `:root`, no início do `<style>` do `index.html`.
**Use sempre o token, nunca a cor ou o tamanho escritos direto no código.**

## Cores

Contraste medido pelo WCAG AA: mínimo de 4,5:1 para texto comum e 3:1 para texto grande (24 px, ou 18,66 px em negrito).

| Token | Cor | Uso | Contraste |
|---|---|---|---|
| `--v` | `#1E3A2F` | Verde KAZA: topo, rodapé, faixas escuras | branco sobre ele: 12,3:1 |
| `--t` | `#A95427` | Terracota: botões principais, links, preços, textos de destaque | 5,3:1 no branco · 4,6:1 no creme |
| `--t-vivo` | `#C4622D` | Terracota original. **Só decoração** (gradientes, anéis dos stories) | 4,1:1: **não usar em texto** |
| `--tl` | `#E8845A` | Terracota clara: texto e ícones **sobre o verde** | 4,6:1 no verde |
| `--a` | `#F5EFE6` | Creme: fundo do site | — |
| `--ch` | `#1A1A1A` | Texto principal | — |
| `--cz` | `#6B635C` | Texto secundário | 5,9:1 no branco · 5,2:1 no creme |
| `--line` | `#E5DCCC` | Bordas e divisórias | — |
| `--ok` / `--ok-bg` | `#187344` / `#DCFCE7` | Sucesso | 5,9:1 no branco · 5,1:1 no creme |
| `--err` / `--err-bg` | `#B91C1C` / `#FEE2E2` | Erro | 6,5:1 no branco |
| `--warn` / `--warn-bg` | `#B45309` / `#FEF3C7` | Atenção | 5,0:1 no branco |
| `--wa` | `#1B7F4B` | Botão WhatsApp | O verde oficial `#25D366` dá só 2:1 com texto branco |

**Texto branco translúcido sobre o verde:** opacidade mínima de `.65`, que dá 6,2:1. Abaixo disso, falha no AA.

## Tipografia

- **Títulos:** `--fd` (Playfair Display).
- **Todo o resto:** `--fb` (DM Sans), inclusive **preços**, que usam `font-variant-numeric: tabular-nums`.

| Token | Tamanho | Uso |
|---|---|---|
| `--t0` | 11 px | Mínimo: selos e legendas curtas. Abaixo disso, só contadores em bolinha |
| `--t1` | 12 px | Rótulos em caixa alta, datas |
| `--t2` | 14 px | Texto padrão, botões, campos |
| `--t3` | 16 px | Parágrafos, campos no celular (evita zoom no iOS) |
| `--t4` | 18 px | Subtítulos |
| `--t5` | 22 px | Títulos de seção |
| `--t6` | 30 px | Títulos de página |
| `--t7` | 40 px | Título principal da home |

## Espaçamento, raios e sombras

- **Espaçamento:** `--s1` 4 · `--s2` 8 · `--s3` 12 · `--s4` 16 · `--s5` 24 · `--s6` 32 · `--s7` 48 · `--s8` 64 px.
- **Raios:** `--r-sm` 8 · `--r-md` 12 · `--r-lg` 16 · `--r-xl` 20 · `--r-full`.
- **Sombras:** `--sh-sm`, `--sh-md`, `--sh-lg`.

## Botões

Monte sempre com `btn` + uma **variante** + um **tamanho**: `class="btn btn-primary btn-md"`.

| Variante | Quando usar |
|---|---|
| `btn-primary` | A ação principal da tela: **uma por tela** |
| `btn-outline` | Ações secundárias |
| `btn-ghost` | Ações discretas: cancelar, fechar |
| `btn-whatsapp` | Só para abrir conversa no WhatsApp |

| Tamanho | Altura mínima |
|---|---|
| `btn-sm` | 36 px, só no computador |
| `btn-md` | 44 px, o alvo de toque mínimo |
| `btn-lg` | 52 px |

Acessórios:
- `btn-block` faz o botão ocupar a largura toda.
- Use `disabled` em vez de esconder um botão que ainda não pode ser usado.

## Componentes de busca

- **`.pill`:** filtro que liga e desliga. Use `aria-pressed`; quando ativo, recebe `.active`.
- **`.seg`:** escolha entre duas opções (Comprar | Alugar).
- **`.fchip`:** filtro ativo removível, com ✕. Agrupe com "Limpar tudo" quando houver dois ou mais.

## Regras de layout e acessibilidade

1. **Mobile first.** Teste em 360, 390, 768 e 1440 px.
2. **Sem `overflow-x: hidden` global.** Se algo transborda, corrija a origem (`minmax(0,1fr)`, `min-width:0`, `overflow-wrap:anywhere`).
3. **Foco visível:** nunca remova o `outline` sem pôr outro no lugar.
4. **Movimento:** respeite `prefers-reduced-motion`.
5. **Dados honestos:** nada de número, selo ou atividade inventados.
   - Sem dado real, mostre o estado vazio.
   - O selo "Verificado" só aparece com verificação efetiva (`is_verified`).
6. **Texto vindo do usuário:** sempre passe por `esc()` antes de colocar no HTML.
