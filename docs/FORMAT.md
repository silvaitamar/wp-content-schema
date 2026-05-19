# Content Schema — Especificação do Formato

> Versão: 1.0
> Este documento define o formato usado em `schema/*.md` e `instances/*.md`.

---

## Princípio de design

Um único formato serve dois propósitos:

- **Briefing** — o assistente lê o arquivo e entende o papel de cada seção e slot
- **Validação** — o assistente usa o frontmatter para checar se o output respeita os constraints

O formato é **Markdown com frontmatter YAML**.
Não é JSON Schema puro (ilegível por humano, sem expressividade narrativa).
Não é Markdown narrativo livre (sem estrutura processável).
É o meio-termo: frontmatter como contrato, body como template.

---

## Estrutura de um arquivo de schema

```
---
[frontmatter YAML — metadados e constraints]
---

[body Markdown — estrutura da página com {{slots}} e notas de contexto]
```

---

## Frontmatter

### Metadados obrigatórios

```yaml
schema: content-schema/v1        # versão do formato — não alterar
layout: <layout-slug>             # identifica qual layout este schema descreve
page_type: <tipo>                 # landing-page | institutional | blog | store
language: pt-BR                   # idioma esperado do conteúdo
```

### Definição de seções

```yaml
sections:
  <section_id>:
    role: "<string — papel desta seção na página>"
    slots:
      <slot_id>:
        type: <tipo>              # ver tipos abaixo
        required: true|false
        [restrições específicas do tipo]
```

### Tipos de slot

| Tipo | Uso | Restrições disponíveis |
|------|-----|----------------------|
| `text` | Texto curto de uma linha | `max_chars`, `min_chars`, `case: upper\|lower\|any`, `style` |
| `paragraph` | Texto de 1–3 frases | `max_chars`, `min_sentences`, `max_sentences` |
| `multiline` | Texto com quebras de linha intencionais | `lines: N` (exato), `html_em: N` (quantos `<em>` permitidos) |
| `list` | Lista de itens | `count: N` (exato) ou `min/max`, `max_chars_per_item` |
| `button_label` | Label de botão/CTA | `max_chars`, `style: uppercase-imperative\|sentence\|any` |
| `image_alt` | Texto alternativo de imagem | `max_chars`, `required` |
| `url` | Link | `placeholder_ok: true\|false` (aceita `#` como placeholder) |

### Restrição `style`

Valores predefinidos para o campo `style` em slots de texto:

| Valor | Significado |
|-------|-------------|
| `uppercase-imperative` | Maiúsculas, verbo no imperativo (CTAs) |
| `uppercase-noun` | Maiúsculas, substantivo/adjetivo (títulos de seção) |
| `sentence` | Primeira letra maiúscula, tom de frase |
| `eyebrow` | Texto curto, maiúsculas, sem pontuação final |
| `any` | Sem restrição de estilo |

---

## Body — sintaxe de template

### Seções

Cada seção é delimitada por um heading H2 com o `section_id`:

```markdown
## hero
```

### Slots

Cada slot é uma linha no formato:

```markdown
**<slot_id>** `{{slot_id}}`
```

Em modo **instância** (preenchido), o `{{slot_id}}` é substituído pelo conteúdo real:

```markdown
**badge** `The Future is Here`
```

Em modo **schema** (template), o `{{slot_id}}` permanece literal — indica onde o conteúdo vai.

### Slots com múltiplos valores

Listas e multilines usam numeração:

```markdown
**bullets** `{{bullet_1}}` / `{{bullet_2}}` / `{{bullet_3}}`
**headline** `{{headline_l1}}` / `{{headline_l2}}` / `{{headline_l3}}`
```

### Notas contextuais

Notas para o assistente ficam em blockquote logo após o slot:

```markdown
**headline** `{{headline_l1}}` / `{{headline_l2}}` / `{{headline_l3}}`
> Uma palavra ou trecho pode receber ênfase visual (itálico + cor de destaque).
> Indicar qual com: `<em>palavra</em>` dentro do slot.
```

---

## Exemplo mínimo completo

### Schema (template vazio)

```markdown
---
schema: content-schema/v1
layout: single-product-lead-capture
page_type: landing-page
language: pt-BR
sections:
  hero:
    role: "Primeira dobra. Objetivo único: capturar e-mail imediatamente."
    slots:
      badge:       { type: text,      max_chars: 30,  style: eyebrow,             required: true }
      headline_l1: { type: text,      max_chars: 20,  style: uppercase-noun,      required: true }
      headline_l2: { type: text,      max_chars: 20,  style: uppercase-noun,      required: true }
      headline_l3: { type: multiline, max_chars: 30,  html_em: 1,                 required: true }
      description: { type: paragraph, max_chars: 180, style: sentence,            required: true }
      bullet_1:    { type: text,      max_chars: 60,  style: sentence,            required: true }
      bullet_2:    { type: text,      max_chars: 60,  style: sentence,            required: true }
      bullet_3:    { type: text,      max_chars: 60,  style: sentence,            required: true }
      cta_label:   { type: button_label, max_chars: 25, style: uppercase-imperative, required: true }
---

## hero
> Primeira dobra. Objetivo único: capturar e-mail.
> Tom: direto, proposta de valor imediata, sem rodeios.

**badge** `{{badge}}`
**headline** `{{headline_l1}}` / `{{headline_l2}}` / `{{headline_l3}}`
> Uma palavra em headline_l3 pode receber `<em>palavra</em>` para destaque visual.

**description** `{{description}}`
**bullets** `{{bullet_1}}` / `{{bullet_2}}` / `{{bullet_3}}`
> Exatamente 3 itens. Cada um começa com verbo ou substantivo de benefício.

**cta_label** `{{cta_label}}`
```

### Instância (preenchida)

```markdown
---
[mesmo frontmatter do schema]
instance:
  source_page_id: 5
  site: ia-wordpress
  exported_at: 2026-05-19
---

## hero
**badge** `The Future is Here`
**headline** `CRIE SITES` / `PROFISSIONAIS` / `COM <em>IA</em> + WP`
**description** `Use IA para acelerar o desenvolvimento e construa sobre a plataforma que sustenta mais de 40% da web. O guia definitivo para produtividade extrema.`
**bullets** `Desenvolvimento 10x mais rápido com prompts otimizados` / `Estruturas de SEO geradas por IA no núcleo do WP` / `Independência de plataformas "fechadas" e caras`
**cta_label** `ENTRAR NA LISTA VIP`
```

---

## Regras de validação

Um output é **válido** se para cada slot:

1. `required: true` → slot não está vazio
2. `max_chars` → `len(valor) <= max_chars`
3. `count: N` → número de itens da lista == N
4. `lines: N` → número de quebras de linha == N - 1
5. `html_em: N` → número de `<em>` no valor <= N
6. `style: uppercase-*` → valor está em maiúsculas
7. `style: uppercase-imperative` → primeiro token é verbo no imperativo

Violações de constraint devem ser reportadas slot a slot antes de devolver o output.

---

## O que este formato NÃO inclui

- **CSS, classes, IDs** — o assistente não precisa saber como o slot é estilizado
- **Estrutura de blocos WP** — irrelevante para quem está gerando copy
- **Lógica de enqueue ou bundle** — separação total de responsabilidades
- **Instruções de implementação** — este módulo é sobre conteúdo, não sobre código
