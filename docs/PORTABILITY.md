# Content Schema — Portabilidade

> Como usar este módulo em qualquer tema de blocos,
> com qualquer assistente de código (Studio Code, Cursor AI, Claude Code, etc.)

---

## O que este módulo é, de forma precisa

Uma convenção de arquivos que vive dentro de um projeto WordPress:

```
<qualquer-projeto>/
├── docs/
│   ├── FORMAT.md    ← especificação do formato (não editar)
│   └── SKILLS.md    ← descrição das operações (não editar)
├── schema/
│   └── <layout>.md  ← template reutilizável por layout
└── instances/
    └── <site>-<pagina>.md  ← conteúdo atual de uma página específica
```

O assistente de código não precisa conhecer este módulo de antemão.
Ele só precisa receber os arquivos certos no momento certo.

**Regra fundamental:** sempre inclua `FORMAT.md` e `SKILLS.md` no contexto antes de qualquer operação. São os documentos que ensinam o protocolo ao assistente — sem eles, ele vai inventar um formato próprio.

---

## Os três casos de uso

### Caso 1 — Exportar o conteúdo de uma página para revisar

**Quando usar:** você quer melhorar a copy de uma página existente com ajuda de IA.

Peça ao seu assistente de código:

```
"Leia docs/FORMAT.md e docs/SKILLS.md.
 Exporte o conteúdo da página [ID ou slug] como Content Schema."
```

Resultado: `instances/<site>-<pagina>.md` pronto para levar a qualquer assistente.

---

### Caso 2 — Gerar nova copy com briefing do negócio

**Quando usar:** você tem um schema de layout e quer gerar copy para um negócio específico.

No assistente externo (Claude.ai, ChatGPT, qualquer LLM), cole o conteúdo de `schema/<layout>.md` e diga:

```
Este é um Content Schema para uma landing page WordPress.
Os {{slots}} estão vazios. Preencha-os com base neste briefing:

Negócio: [descreva o negócio]
Produto: [o que está sendo oferecido]
Público: [quem é o cliente ideal]
Tom: [formal / conversacional / técnico / inspiracional]
Diferenciais: [o que torna este produto único]

Verifique os max_chars de cada slot antes de devolver
e reporte violações.
```

---

### Caso 3 — Aplicar uma instância preenchida na página

**Quando usar:** você tem uma instância revisada e quer publicá-la no WordPress.

Peça ao seu assistente de código:

```
"Leia docs/FORMAT.md e docs/SKILLS.md.
 Aplique o conteúdo de instances/<site>-<pagina>.md na página [ID]."
```

---

## Como usar em um novo projeto (tema diferente)

### Passo 1 — Copiar os arquivos base

```bash
cp docs/FORMAT.md  /seu-novo-projeto/docs/
cp docs/SKILLS.md  /seu-novo-projeto/docs/
```

Os schemas em `schema/` vão junto se o novo projeto usar o mesmo layout.
A pasta `instances/` começa vazia no novo projeto.

### Passo 2 — Gerar o schema do novo layout

Se o novo tema usa um layout diferente, peça:

```
"Leia docs/FORMAT.md.
 Analise o post_content da página [ID] e crie um schema
 para o layout desta página em schema/<nome-do-layout>.md."
```

O assistente vai identificar as seções, mapear cada campo de texto como slot tipado, e definir os constraints com base no conteúdo existente. Você revisa e ajusta — o schema fica pronto para reutilizar.

### Passo 3 — Usar normalmente

A partir daí, os três casos de uso acima funcionam para o novo projeto.

---

## Portabilidade por ambiente

### Studio Code

Funciona nativamente. WP-CLI é nativo, o assistente tem acesso ao sistema de arquivos e ao contexto do projeto.

```
"Leia docs/FORMAT.md e docs/SKILLS.md,
 depois exporte a página [X] como Content Schema."
```

### Cursor AI

Cursor lê arquivos do projeto via `@mention` no chat.

```
@docs/FORMAT.md
@docs/SKILLS.md

Exporte o post_content da página ID 5 como Content Schema.
WP-CLI: wp --path=C:/Users/.../meu-site post get 5 --field=post_content
```

### Claude Code

Acesso nativo ao sistema de arquivos. Instrua a ler os dois arquivos antes de qualquer operação.

```
Leia os arquivos:
- docs/FORMAT.md
- docs/SKILLS.md

Depois exporte o conteúdo da página [ID] do WordPress em [caminho].
```

### Claude.ai / ChatGPT (sem acesso ao projeto)

Você faz a ponte manualmente:

```bash
# Pegar o conteúdo da página
wp --path=/caminho/do/wp post get 5 --field=post_content
```

Cole o output junto com o conteúdo de `FORMAT.md` e peça a exportação.

Para aplicar, o assistente gera o `post_content` final e você roda:

```bash
wp --path=/caminho/do/wp post update 5 --post_content="[conteúdo gerado]"
```

---

## Resumo por ambiente

| Ambiente | Acesso ao projeto | WP-CLI | Esforço |
|----------|-------------------|--------|---------|
| Studio Code | Nativo | Nativo | Mínimo |
| Cursor AI | Via @mention | Manual (caminho) | Baixo |
| Claude Code | Nativo | Manual (caminho) | Baixo |
| Claude.ai / ChatGPT | Nenhum | Manual (terminal) | Médio |

---

## Limitações atuais

**`apply-content` é a skill mais delicada.**
O `post_content` do WP contém o texto em dois lugares: no atributo JSON do bloco e no HTML renderizado. Ambos precisam ser atualizados e precisam bater. Ambientes com WP-CLI nativo lidam bem porque o WP reprocessa o bloco na atualização. Ambientes sem WP-CLI exigem mais cuidado na construção do `post_content` final.

**O schema não cobre imagens.**
Alt text está nos slots (`image_alt`), mas upload e troca de imagens ficam fora do escopo deste módulo.

**O schema é por layout, não por tema.**
Se dois temas diferentes implementam a mesma estrutura de página, o mesmo schema serve para ambos.
