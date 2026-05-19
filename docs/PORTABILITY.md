# Content Schema — Portabilidade

> Como usar este módulo em qualquer tema de blocos,
> com qualquer assistente de código (Studio Code, Cursor AI, Claude Code, etc.)

---

## O que este módulo é, de forma precisa

Uma convenção de dois arquivos que vive dentro de um projeto WordPress:

```
<qualquer-projeto>/
└── .gutenlab/
    └── content-schema/
        ├── FORMAT.md          ← especificação do formato (não editar)
        ├── SKILLS.md          ← descrição das operações (não editar)
        ├── schema/
        │   └── <layout>.md    ← template reutilizável por layout
        └── instances/
            └── <site>-<page>.md  ← conteúdo atual de uma página específica
```

O assistente de código não precisa conhecer este módulo de antemão.
Ele só precisa receber os arquivos certos no momento certo.

---

## Os três casos de uso

### Caso 1 — Exportar o conteúdo de uma página para revisar com outro assistente

**Quando usar:** você quer melhorar a copy de uma página existente com ajuda externa.

**O que você faz:**

```
Peça ao assistente de código:
"Leia FORMAT.md e SKILLS.md em .gutenlab/content-schema/.
 Depois exporte o conteúdo da página [ID ou slug] como Content Schema
 seguindo o formato especificado."
```

**O que o assistente vai fazer:**
1. Ler `FORMAT.md` para entender o formato
2. Ler `SKILLS.md` para entender a skill `export-content-schema`
3. Ler o `post_content` da página via WP-CLI
4. Verificar se existe um schema para o layout em `schema/`
5. Gerar `instances/<site>-<page>.md` com os slots preenchidos
6. Se o schema não existir para o layout, gerar também `schema/<layout>.md`

**O que você recebe:**
Um arquivo `instances/<site>-<page>.md` que você pode levar para qualquer outro assistente.

---

### Caso 2 — Gerar nova copy para uma página com briefing do negócio

**Quando usar:** você tem um schema de layout pronto e quer gerar copy para um negócio específico.

**O que você faz no assistente externo (Claude.ai, ChatGPT, qualquer LLM):**

```
Cole o conteúdo de schema/<layout>.md e diga:

"Este é um Content Schema para uma landing page WordPress.
 Os {{slots}} estão vazios. Preencha-os com base neste briefing:

 Negócio: [descreva o negócio]
 Produto: [o que está sendo oferecido]
 Público: [quem é o cliente ideal]
 Tom: [formal/informal/técnico/inspiracional/etc]
 Diferenciais: [o que torna este produto único]

 Antes de devolver, verifique os max_chars de cada slot
 e reporte violações."
```

**O que você recebe:**
O schema preenchido — uma instância nova, pronta para ser aplicada.

---

### Caso 3 — Aplicar uma instância preenchida de volta na página

**Quando usar:** você tem uma instância revisada/gerada e quer publicá-la no WordPress.

**O que você faz:**

```
Peça ao assistente de código:
"Leia FORMAT.md e SKILLS.md em .gutenlab/content-schema/.
 Aplique o conteúdo de instances/<site>-<page>.md na página [ID]
 seguindo a skill apply-content."
```

**O que o assistente vai fazer:**
1. Ler `FORMAT.md` e `SKILLS.md`
2. Parsear a instância slot a slot
3. Carregar o `post_content` atual da página
4. Substituir o texto dos slots na estrutura de blocos existente
5. Validar os constraints do frontmatter
6. Aplicar via WP-CLI e tirar screenshot

---

## Como usar em um novo projeto (tema diferente)

### Passo 1 — Copiar o módulo

O módulo inteiro fica em `.gutenlab/content-schema/`. Copie a pasta para o novo projeto:

```
cp -r /Studio/<projeto-origem>/.gutenlab/content-schema \
      /Studio/<novo-projeto>/.gutenlab/content-schema
```

Os arquivos `FORMAT.md`, `README.md` e `SKILLS.md` são imutáveis — vão junto sem alteração.
A pasta `schema/` vai junto se o novo projeto usar o mesmo layout.
A pasta `instances/` começa vazia no novo projeto.

### Passo 2 — Gerar o schema do novo layout (se for diferente)

Se o novo tema usa um layout diferente (página institucional, blog com sidebar, loja), peça:

```
"Leia FORMAT.md em .gutenlab/content-schema/.
 Analise o post_content da página [ID] e crie um schema
 para o layout desta página em schema/<nome-do-layout>.md."
```

O assistente vai:
- Identificar as seções e seus papéis
- Mapear cada campo de texto como slot tipado
- Definir os constraints (max_chars, count, style) com base no conteúdo existente
- Salvar o schema em `schema/<nome-do-layout>.md`

Você revisa, ajusta se necessário, e o schema fica pronto para reutilizar.

### Passo 3 — Usar normalmente

A partir daí, os três casos de uso acima funcionam para o novo projeto.

---

## Portabilidade por ambiente

### Studio Code (hoje)

Funciona nativamente. O Studio Code tem acesso ao sistema de arquivos, ao WP-CLI
e ao contexto do projeto. Basta referenciar os arquivos do módulo nos pedidos.

**Pedido tipo:**
```
"Leia .gutenlab/content-schema/FORMAT.md e SKILLS.md,
 depois exporte a página [X] como Content Schema."
```

### Cursor AI

Cursor lê arquivos do projeto diretamente. Abra os arquivos do módulo no contexto
(@ mention no chat) antes de fazer o pedido.

**Pedido tipo:**
```
@.gutenlab/content-schema/FORMAT.md
@.gutenlab/content-schema/SKILLS.md

Exporte o conteúdo da página [X] como Content Schema.
O projeto é um WordPress local em [caminho].
Use WP-CLI: wp --path=[caminho/wp] post get [ID] --field=post_content
```

### Claude Code

Funciona como o Cursor — lê o sistema de arquivos diretamente.

**Pedido tipo:**
```
Leia os arquivos:
- .gutenlab/content-schema/FORMAT.md
- .gutenlab/content-schema/SKILLS.md

Depois exporte o conteúdo da página [ID] do WordPress em [caminho]
como Content Schema seguindo o formato especificado.
```

### Assistente externo sem acesso ao projeto (Claude.ai, ChatGPT)

Para exportação: você precisa rodar o WP-CLI manualmente e colar o output.

```bash
# Pegar o post_content
wp --path=/caminho/do/wp post get 5 --field=post_content
```

Cole o output junto com o conteúdo de `FORMAT.md` e peça ao assistente para
gerar a instância.

Para aplicação: o assistente gera o `post_content` final, você aplica:

```bash
wp --path=/caminho/do/wp post update 5 --post_content="[conteúdo gerado]"
```

---

## O que o assistente precisa receber, sempre

Independente do ambiente, a skill só funciona se o assistente receber:

| Para exportar | Para aplicar |
|--------------|-------------|
| `FORMAT.md` | `FORMAT.md` |
| `SKILLS.md` | `SKILLS.md` |
| `post_content` da página (via WP-CLI ou colado) | Instância preenchida |
| Schema do layout (se existir) | Schema do layout (para validar) |
| — | `post_content` atual (para preservar estrutura de blocos) |

**Regra prática:** sempre inclua `FORMAT.md` e `SKILLS.md` no contexto.
São os documentos que ensinam o assistente o protocolo — sem eles,
o assistente vai inventar um formato próprio e a interoperabilidade se perde.

---

## Limitações atuais (honestas)

**A skill `apply-content` é a mais delicada.**
Substituir texto em blocos WP sem quebrar a estrutura exige precisão.
O assistente precisa entender que o `post_content` do WP é HTML comentado
(`<!-- wp:heading -->...<!-- /wp:heading -->`) e que o texto está em dois
lugares: no atributo JSON do bloco E no HTML renderizado. Ambos precisam
bater. Se o assistente atualizar só um dos dois, o bloco fica inválido no editor.

Ambientes com WP-CLI nativo (Studio Code) lidam melhor com isso porque
podem rodar `wp post update` que deixa o WP reprocessar o bloco.
Ambientes sem WP-CLI precisam de mais cuidado na construção do `post_content`.

**O schema não cobre imagens.**
Alt text de imagens está nos slots (`image_alt`), mas as imagens em si
(upload, troca de foto) não são gerenciadas por este módulo.

**O schema é por layout, não por tema.**
Se dois temas diferentes implementam a mesma estrutura de página
(hero + problem + benefits + cta), o mesmo schema serve para ambos.
Se um tema tem um layout completamente diferente, um novo schema precisa ser gerado.

---

## Resumo em uma linha por ambiente

| Ambiente | Como usar |
|----------|-----------|
| **Studio Code** | Referencie `FORMAT.md` + `SKILLS.md` no pedido. WP-CLI é nativo. |
| **Cursor AI** | `@mention` os dois arquivos no chat. Fornecer caminho do WP para WP-CLI. |
| **Claude Code** | Leia os dois arquivos no prompt. Igual ao Cursor. |
| **Claude.ai / ChatGPT** | Cole `FORMAT.md` + output do WP-CLI manualmente. Aplique o resultado via terminal. |