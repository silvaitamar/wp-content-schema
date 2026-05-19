# Content Schema — Skills

> As duas operações deste módulo: exportar e aplicar.
> Hoje: executadas manualmente com ajuda do Studio Code.
> Futuro: skills automatizadas de um agente.

---

## Skill 1 — `export-content-schema`

**O que faz:** lê uma página WordPress e produz dois arquivos:
- `schema/<layout>.md` — template com `{{slots}}` vazios (se o layout ainda não tiver schema)
- `instances/<site>-<page>.md` — instância preenchida com o conteúdo atual

**Quando usar:**
- Primeira vez que um layout novo é documentado
- Quando quiser passar o conteúdo atual para um assistente externo revisar
- Quando quiser auditar o que está publicado

### Como executar hoje (manual)

Pedir ao Studio Code:

```
"Exporte o conteúdo completo da [página/post ID X] como Content Schema
 para eu revisar com outro assistente."
```

O Studio Code vai:
1. Ler o `post_content` via `wp_cli post get <id> --field=post_content`
2. Ler `parts/header.html` e `parts/footer.html` se relevante
3. Verificar se existe `schema/<layout>.md` em `.gutenlab/content-schema/schema/`
4. Gerar `instances/<site>-<slug>.md` preenchida
5. Se o schema do layout não existir, gerar também `schema/<layout>.md`

### Inputs

| Input | Obrigatório | Descrição |
|-------|------------|-----------|
| `page_id` ou `page_slug` | Sim | Qual página exportar |
| `site` | Sim (implícito no contexto) | Nome do site Studio ativo |
| `layout` | Não | Se omitido, inferido do template usado pela página |

### Output

```
.gutenlab/content-schema/
├── schema/<layout>.md          ← criado se não existia
└── instances/<site>-<slug>.md  ← sempre recriado (sobrescreve)
```

### Formato do output

Ver `FORMAT.md` para a especificação completa.
A instância é o que você entrega para outro assistente.
O schema é o que você guarda para reutilizar com outros sites.

---

## Skill 2 — `apply-content`

**O que faz:** lê uma instância preenchida (gerada por você ou por outro assistente),
valida os constraints do schema correspondente, e aplica o conteúdo na página via WP-CLI.

**Quando usar:**
- Depois de revisar / melhorar a copy com outro assistente
- Quando quiser testar uma variação de copy sem editar manualmente no WP
- Quando um agente gerar a copy e você quiser aplicá-la com confirmação

### Como executar hoje (manual)

Pedir ao Studio Code:

```
"Aplique o conteúdo do arquivo [instances/ia-wordpress-home.md] na página [ID X]."
```

Ou, após receber copy de outro assistente:

```
"Aqui está o novo conteúdo da landing page [colar instância preenchida].
 Valide e aplique na página Home do site IA+WordPress."
```

O Studio Code vai:
1. Parsear a instância recebida (slots por seção)
2. Carregar o schema correspondente para validar constraints
3. Reportar qualquer violação antes de aplicar
4. Se válido: gerar o `post_content` com os novos textos preservando toda a estrutura de blocos
5. Aplicar via `wp_cli post update <id> --post_content="..."`
6. Tirar screenshot para confirmar visualmente

### Validação antes de aplicar

Para cada slot, verificar:
- `required` → não vazio
- `max_chars` → tamanho dentro do limite
- `count` → número de itens correto (listas)
- `lines` → número de linhas correto (multiline)
- `html_em` → número de `<em>` dentro do limite

Se houver violações: reportar e perguntar se quer aplicar mesmo assim ou corrigir primeiro.

### O que apply-content preserva (nunca altera)

- Estrutura de todos os blocos (`<!-- wp:group -->`, `<!-- wp:heading -->`, etc.)
- Atributos JSON dos blocos (`className`, `align`, `layout`, `style`, etc.)
- Hierarquia H1/H2/H3
- Quantidade de itens em listas e grids
- Tags HTML semânticas (`<em>`, `<strong>`, `<span class="...">`)
- Âncoras e IDs (`id="beneficios"`, `id="cta"`)
- URLs de imagens

### O que apply-content substitui

- Texto visível dentro dos elementos de conteúdo
- Placeholders de formulários
- Labels de botões
- Alt text de imagens (se fornecido na instância)

---

## Fluxo completo de uso hoje

```
┌─────────────────────────────────────────────────────┐
│  VOCÊ                                               │
│                                                     │
│  1. "Exporte a LP como Content Schema"              │
│           ↓                                         │
│  Studio Code gera:                                  │
│    instances/ia-wordpress-home.md   ←── instância   │
│    schema/single-product-...md      ←── template    │
│           ↓                                         │
│  2. Você abre instances/ia-wordpress-home.md        │
│     e leva para outro assistente com o briefing     │
│     do seu negócio real                             │
│           ↓                                         │
│  Assistente externo devolve instância preenchida    │
│  com a nova copy                                    │
│           ↓                                         │
│  3. "Aplique este conteúdo na página Home"          │
│           ↓                                         │
│  Studio Code valida + aplica + screenshot           │
└─────────────────────────────────────────────────────┘
```

---

## Fluxo futuro (agente autônomo)

```
┌─────────────────────────────────────────────────────┐
│  USUÁRIO                                            │
│                                                     │
│  "Gere o conteúdo da minha landing page.            │
│   Meu negócio é [X], público [Y], tom [Z]."         │
│           ↓                                         │
│  Agente carrega schema do layout                    │
│           ↓                                         │
│  Agente gera instância preenchida                   │
│           ↓                                         │
│  Agente valida contra constraints                   │
│           ↓                                         │
│  Agente apresenta preview do conteúdo               │
│           ↓                                         │
│  Usuário aprova (ou pede ajustes)                   │
│           ↓                                         │
│  Agente aplica via apply-content                    │
│           ↓                                         │
│  Screenshot de confirmação                          │
└─────────────────────────────────────────────────────┘
```

---

## Separação de responsabilidades

| Responsabilidade | Este módulo | Módulo do tema |
|-----------------|-------------|----------------|
| Estrutura de blocos WP | ✗ | ✓ |
| CSS e estilização | ✗ | ✓ |
| Conteúdo textual | ✓ | ✗ |
| Constraints do layout | ✓ (frontmatter) | ✗ |
| SEO (meta, OG, JSON-LD) | ✗ | ✗ (plugin) |
| Imagens (upload, crop) | ✗ | ✗ (Media Library) |

Este módulo conhece **o que cabe em cada espaço**.
Não conhece **como esse espaço é renderizado**.
