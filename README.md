# wp-content-schema

**Um protocolo de modelagem de conteúdo para temas de blocos WordPress.**
Extrai schemas de conteúdo com consciência de layout de páginas Gutenberg, gera copy com qualquer assistente de IA, e aplica o resultado de volta — preservando a estrutura de blocos.

> Desenvolvido durante a construção do workflow [GutenLab](https://github.com/silvaitamar) para implementação automatizada de block themes. Começa como ferramenta manual. Evolui para agente autônomo.

---

## O problema

Você tem um tema de blocos WordPress customizado — uma landing page, um site institucional, uma página de produto. O layout está pronto. Agora você precisa de conteúdo que caiba nele.

As ferramentas de IA para WordPress existentes se dividem em dois grupos:

- **Geradores de conteúdo com IA** (GetGenie, AI Engine, Jetpack AI) — geram texto livre dentro do editor. Não sabem que o texto que estão escrevendo é um headline de hero com limite de 22 caracteres, ou um bento grid que exige exatamente 4 cards.
- **Construtores de sites com IA** (Starter Templates, Elementor AI) — geram layout + conteúdo juntos, de uma vez, na criação do site. Você não pode pegar um layout customizado e populá-lo. Não é iterável, não é portável, vendor lock-in total.

Nenhum entende os **constraints do layout**. Nenhum funciona com o seu layout customizado. Nenhum é portável entre assistentes de IA.

## A solução

Um protocolo de dois arquivos por layout:

| Arquivo | O que é | Quem lê |
|---------|---------|---------|
| `schema/<layout>.md` | Template com `{{slots}}` vazios + constraints no frontmatter | Qualquer assistente de IA |
| `instances/<site>-<pagina>.md` | Schema preenchido com o conteúdo atual da página | Humano revisando / assistente de IA |

O **schema** define o que cabe em cada espaço. A **instância** é o que está lá agora.

Qualquer assistente de IA que leia Markdown consegue usar este protocolo. Nenhum plugin necessário para gerar conteúdo. Sem vendor lock-in.

---

## Como funciona

```
1. Exportar                      2. Gerar                       3. Aplicar
────────────────────────         ──────────────────────────     ────────────────────────
Ler post_content da página  →    Passar instância.md +      →   IA preenche {{slots}}
Mapear texto nos slots           briefing do negócio             respeitando constraints
Escrever instances/*.md          para qualquer LLM               Aplicar via WP-CLI
```

### Passo 1 — Exportar uma página como Content Schema

Usando o Studio Code (ou qualquer ambiente com acesso ao WP-CLI):

```
"Leia docs/FORMAT.md e docs/SKILLS.md.
 Exporte o conteúdo da página ID 5 como Content Schema."
```

Resultado: `instances/meu-site-home.md` com todos os slots de texto preenchidos.

### Passo 2 — Gerar nova copy

Leve `instances/meu-site-home.md` para qualquer assistente de IA com o briefing do seu negócio:

```
Este é um Content Schema para uma landing page WordPress.
Os slots contêm o conteúdo atual.

Meu negócio: [descreva seu negócio]
Produto: [o que está sendo oferecido]
Público: [quem é o cliente ideal]
Tom: [formal / conversacional / técnico]
Diferenciais: [o que torna seu produto único]

Reescreva o conteúdo para o meu negócio. Respeite os constraints
do frontmatter (max_chars, count, style). Reporte violações
antes de devolver.
```

### Passo 3 — Aplicar o resultado

De volta ao seu ambiente de desenvolvimento:

```
"Aplique o conteúdo de instances/meu-site-home.md na página ID 5.
 Valide os constraints e preserve a estrutura de blocos."
```

---

## Início rápido

### Pré-requisitos

- Site WordPress com acesso ao WP-CLI
- Qualquer assistente de IA (Claude, GPT-4, Cursor AI, Claude Code, Studio Code)

### Instalação

```bash
# Clone na pasta .gutenlab do seu projeto (ou onde preferir)
git clone https://github.com/silvaitamar/wp-content-schema.git

# Ou copie apenas os arquivos necessários
cp docs/FORMAT.md docs/SKILLS.md seu-projeto/
```

Nenhum plugin WordPress para instalar. Nenhuma chave de API. Nenhuma configuração.

### Exportar seu primeiro schema

```bash
# Pegar o conteúdo da página
wp post get 5 --field=post_content > /tmp/conteudo-pagina.html

# Depois passe para o seu assistente de IA junto com FORMAT.md e SKILLS.md
# O assistente vai gerar instances/<seu-site>-<pagina>.md
```

---

## Estrutura de arquivos

```
wp-content-schema/
├── README.md                          ← você está aqui
├── LICENSE
├── docs/
│   ├── FORMAT.md                      ← especificação do formato Content Schema
│   ├── SKILLS.md                      ← operações de exportação e aplicação
│   └── PORTABILITY.md                 ← como usar em qualquer ambiente
├── schema/
│   └── single-product-lead-capture.md ← template reutilizável (slots vazios)
├── instances/
│   └── .gitkeep                       ← suas instâncias ficam aqui (no .gitignore)
├── src/
│   └── README.md                      ← roadmap: WP-CLI command, plugin
└── examples/
    └── ia-wordpress/
        └── home.md                    ← exemplo real de instância preenchida
```

---

## Visão geral do formato

Cada arquivo de schema tem um frontmatter YAML definindo os constraints dos slots e um body Markdown com placeholders `{{slot}}`:

```markdown
---
schema: content-schema/v1
layout: single-product-lead-capture
sections:
  hero:
    role: "Primeira dobra. Objetivo único: captura de e-mail."
    slots:
      headline_l1: { type: text, max_chars: 22, style: uppercase-noun, required: true }
      headline_l2: { type: text, max_chars: 22, style: uppercase-noun, required: true }
      headline_l3: { type: text, max_chars: 30, html_em: 1,            required: true }
      description: { type: paragraph, max_chars: 200,                  required: true }
      cta_label:   { type: button_label, max_chars: 25, style: uppercase-imperative, required: true }
---

## hero
> Primeira dobra. Proposta de valor em menos de 5 segundos.

**headline** `{{headline_l1}}` / `{{headline_l2}}` / `{{headline_l3}}`
**description** `{{description}}`
**cta_label** `{{cta_label}}`
```

Especificação completa em [`docs/FORMAT.md`](docs/FORMAT.md).

---

## Schemas disponíveis

| Schema | Descrição do layout | Seções |
|--------|--------------------|--------|
| [`single-product-lead-capture`](schema/single-product-lead-capture.md) | Landing page de produto único com captura de e-mail | Hero, Problem, Benefits (bento), Contents, Author, CTA |

**Quer contribuir com um schema para um layout diferente?** Veja [Como contribuir](#como-contribuir).

---

## Ambientes suportados

| Ambiente | Como usar |
|----------|-----------|
| **WP Studio Code** | Referencie `docs/FORMAT.md` + `docs/SKILLS.md` no pedido. WP-CLI é nativo. |
| **Cursor AI** | `@mention` nos dois arquivos de docs. Forneça o caminho do WP para os comandos WP-CLI. |
| **Claude Code** | Leia os dois arquivos de docs no início de cada sessão. |
| **Claude.ai / ChatGPT** | Cole o conteúdo do `FORMAT.md` + output do WP-CLI manualmente. Aplique o resultado via terminal. |

---

## Roadmap

- [x] **v0.1 — Protocolo manual** *(atual)* — exportação e aplicação via instruções para assistente de IA
- [ ] **v0.2 — WP-CLI command** — `wp content-schema export <page_id>` e `wp content-schema apply <arquivo>`
- [ ] **v0.3 — Inferência de schema** — gerar schema automaticamente a partir de qualquer página existente
- [ ] **v1.0 — Plugin WordPress** — interface no wp-admin, editor de schemas, aplicação com preview de diff

---

## Como contribuir

Contribuições são bem-vindas. Veja [`CONTRIBUTING.md`](CONTRIBUTING.md) para orientações.

As contribuições mais úteis agora:
- **Novos schemas** para layouts comuns (blog, página institucional, pricing, WooCommerce)
- **Exemplos reais** — instâncias preenchidas mostrando o protocolo funcionando na prática
- **Correções** na especificação do `FORMAT.md`

---

## Licença

GPL v2 ou posterior — mesma licença do core do WordPress.
Veja [`LICENSE`](LICENSE) para o texto completo.

---

## Autor

**Itamar Silva** — Desenvolvedor full-stack especializado em WordPress, FSE e arquitetura de block themes.
Desenvolvido como parte do projeto [GutenLab](https://github.com/silvaitamar).