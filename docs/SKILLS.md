# Content Schema — Skills

> As duas operações deste módulo: exportar e aplicar.
> Hoje: executadas manualmente com ajuda de um assistente de código.
> Futuro: skills automatizadas de um agente.

---

## Skill 1 — `export-content-schema`

**O que faz:** lê uma página WordPress e produz dois arquivos:
- `schema/<layout>.md` — template com `{{slots}}` vazios (se o layout ainda não tiver schema)
- `instances/<site>-<pagina>.md` — instância preenchida com o conteúdo atual

**Quando usar:**
- Primeira vez que um layout novo é documentado
- Quando quiser passar o conteúdo atual para um assistente externo revisar
- Quando quiser auditar o que está publicado

### Como executar hoje (manual)

Peça ao seu assistente de código:

```
"Leia docs/FORMAT.md e docs/SKILLS.md.
 Exporte o conteúdo da página [ID ou slug] como Content Schema."
```

O assistente vai:
1. Ler o `post_content` via `wp post get <id> --field=post_content`
2. Ler `parts/header.html` e `parts/footer.html` se relevante
3. Verificar se existe `schema/<layout>.md`
4. Gerar `instances/<site>-<slug>.md` com os slots preenchidos
5. Se o schema do layout não existir, gerar também `schema/<layout>.md`

### Inputs

| Input | Obrigatório | Descrição |
|-------|------------|-----------|
| `page_id` ou `page_slug` | Sim | Qual página exportar |
| `site` | Sim (implícito no contexto) | Nome do site ativo |
| `layout` | Não | Se omitido, inferido do template usado pela página |

### Output

```
schema/<layout>.md          ← criado se não existia
instances/<site>-<slug>.md  ← sempre recriado (sobrescreve)
```

---

## Skill 2 — `apply-content`

**O que faz:** lê uma instância preenchida, valida os constraints do schema correspondente, e aplica o conteúdo na página via WP-CLI.

**Quando usar:**
- Depois de revisar ou melhorar a copy com outro assistente
- Quando quiser testar uma variação de copy sem editar manualmente no WP
- Quando um agente gerar a copy e você quiser aplicá-la com confirmação

### Como executar hoje (manual)

Peça ao seu assistente de código:

```
"Aplique o conteúdo do arquivo instances/meu-site-home.md na página ID X."
```

Ou, após receber copy de outro assistente:

```
"Aqui está o novo conteúdo da landing page [colar instância preenchida].
 Valide e aplique na página Home do site [nome do site]."
```

O assistente vai:
1. Parsear a instância recebida (slots por seção)
2. Carregar o schema correspondente para validar constraints
3. Reportar qualquer violação antes de aplicar
4. Se válido: gerar o `post_content` com os novos textos preservando toda a estrutura de blocos
5. Aplicar via `wp post update <id> --post_content="..."`
6. Tirar screenshot para confirmação visual

### O que `apply-content` preserva (nunca altera)

- Estrutura de todos os blocos (`<!-- wp:group -->`, `<!-- wp:heading -->`, etc.)
- Atributos JSON dos blocos (`className`, `align`, `layout`, `style`, etc.)
- Hierarquia de headings (H1/H2/H3)
- Quantidade de itens em listas e grids
- Tags HTML semânticas (`<em>`, `<strong>`, `<span class="...">`)
- Âncoras e IDs (`id="beneficios"`, `id="cta"`)
- URLs de imagens

### O que `apply-content` substitui

- Texto visível dentro dos elementos de conteúdo
- Placeholders de formulários
- Labels de botões
- Alt text de imagens (se fornecido na instância)

---

## Fluxo completo de uso hoje

```
1. Você pede a exportação
         ↓
   Assistente gera instances/meu-site-home.md
         ↓
2. Você leva o arquivo para outro assistente
   junto com o briefing do negócio
         ↓
   Assistente externo devolve instância
   com a nova copy preenchida
         ↓
3. Você pede a aplicação
         ↓
   Assistente valida + aplica + screenshot
```

---

## O que NÃO é responsabilidade destas skills

| Responsabilidade | Este módulo | Quem resolve |
|-----------------|-------------|-------------|
| Estrutura de blocos WP | ✗ | Tema / desenvolvedor |
| CSS e estilização | ✗ | Tema / desenvolvedor |
| Conteúdo textual | ✓ | Este módulo |
| Constraints do layout | ✓ (frontmatter) | Este módulo |
| SEO (meta, OG, JSON-LD) | ✗ | Plugin de SEO |
| Imagens (upload, crop) | ✗ | Media Library |
