# Pesquisa de Mercado — Content Schema para Block Themes

> Baseada em dados primários coletados em 2026-05-19.
> Fontes: WordPress.org Plugin Repository API, GitHub Search API,
> análise de produtos SaaS adjacentes.
> Metodologia: pesquisa sistemática por termos, análise de install counts,
> análise de descrições de funcionalidade.

---

## Contexto: o que estamos avaliando

Um sistema que:
1. Extrai a estrutura de conteúdo de uma página WordPress (layout + constraints por slot)
2. Permite que um agente/assistente gere copy respeitando esses constraints
3. Aplica o resultado de volta na página preservando a estrutura de blocos

A pergunta central: **isso já existe? Em que forma? Qual o gap?**

---

## O que o mercado tem hoje

### Categoria 1 — AI Content Writers para WordPress
*"Gere texto com IA dentro do WP"*

| Plugin | Installs | O que faz |
|--------|----------|-----------|
| Yoast SEO (com AI) | 10.000.000 | Gera meta descriptions e títulos SEO |
| GetGenie | 80.000 | 37+ templates de copy, pesquisa de keywords |
| AI Engine | 100.000 | Framework AI genérico, chatbot, geração de texto |
| AI Puffer (ex-AI Power) | 10.000 | Auto-blogging, geração de posts |
| BotWriter | 2.000 | AI writer focado em blog/WooCommerce |

**O que fazem:** geram texto dentro do editor do WP, geralmente via sidebar ou bloco dedicado.
**O que NÃO fazem:** nenhum deles entende a estrutura do layout da página para gerar copy que caiba.
Eles geram texto livre e o usuário decide onde colocar.

---

### Categoria 2 — AI Website Builders / Starter Templates
*"Crie um site completo com IA a partir de um briefing"*

| Produto | Installs | O que faz |
|---------|----------|-----------|
| Starter Templates (BSF/Astra) | 2.000.000 | Gera site completo com AI a partir de nome do negócio |
| Elementor AI | integrado ao Elementor (10M) | Gera seções e copy dentro do builder |
| Wix AI (SaaS) | N/A | Gera site completo a partir de briefing |
| Framer AI (SaaS) | N/A | Gera landing pages com copy a partir de prompt |
| 10Web AI (SaaS) | N/A | Gera sites WordPress com AI |

**Starter Templates** é o player mais próximo do que estamos construindo e merece análise detalhada:

```
Fluxo do Starter Templates AI:
  1. Seleciona o tipo de site (portfolio, business, landing page...)
  2. Informa o nome do negócio e descrição curta
  3. AI gera o site inteiro com layout + copy personalizada
  4. Usuário recebe site pronto para editar
```

**Parece igual. Mas há diferenças fundamentais:**

| Dimensão | Starter Templates AI | Content Schema (nosso) |
|----------|---------------------|----------------------|
| Quando atua | Na criação do site (zero) | Em sites já existentes |
| Layout | Template pré-definido pela ferramenta | Layout do usuário, feito sob medida |
| Copy | Gerada com o layout (acopladas) | Gerada para um layout já existente |
| Constraints | Implícitos no template | Explícitos no schema (max_chars, count, style) |
| Aplicação | Recria o post do zero | Substitui apenas o texto, preserva estrutura |
| Iteração | Uma vez (criação) | Múltiplas vezes (campanha A/B, novo negócio, rebranding) |
| Portabilidade | Funciona só com templates do plugin | Funciona com qualquer layout, qualquer assistente |

**A diferença crítica:** Starter Templates gera o site *junto* com o conteúdo, em uma única operação. Não existe o conceito de "tenho um layout customizado feito por um designer/agente, quero popular com o conteúdo do meu negócio específico". Eles vendem o layout E o conteúdo como pacote — e o usuário fica preso nessa combinação.

---

### Categoria 3 — Headless CMS com Content Modeling
*"Defina a estrutura do conteúdo, depois popule"*

| Produto | Contexto |
|---------|---------|
| Contentful | Headless CMS — content model explícito por tipo |
| Sanity | Headless CMS — schema tipado com validação |
| Storyblok | Visual headless — components com slots |
| Prismic | Slices-based — seções com campos tipados |

**Este é o paralelo técnico mais próximo.** Contentful, Sanity e Prismic têm exatamente o conceito de "content schema com slots tipados e constraints". Um `landing-page` entry no Contentful tem campos `headline` (text, max 80), `bullets` (list, count 3), `cta_label` (text, max 25) — exatamente o que modelamos.

A diferença: esses são sistemas headless. O conteúdo existe separado do layout, servido via API, renderizado por um frontend desacoplado. O WordPress é monolítico — o conteúdo e a estrutura de blocos coexistem no mesmo `post_content`. Ninguém portou essa abordagem de content modeling para o Gutenberg de forma que seja iterável por IA.

---

### Categoria 4 — AI Agents para CMS (emergente, 2025-2026)

| Projeto | Stars | O que faz |
|---------|-------|-----------|
| `illodev/markdown-negotiation-for-agents` | 1 | Plugin WP que serve conteúdo como Markdown para agentes AI via HTTP content negotiation |
| `devmohsin/wp-agent-ai` | 0 | "Intelligent content assistant for Gutenberg" — sem detalhes públicos |

**Observação:** ambos criados em 2026 (fevereiro e março), zero tração. O espaço de "AI agents operando sobre conteúdo WordPress" praticamente não existe ainda como categoria de mercado.

O `markdown-negotiation-for-agents` é interessante como sinal: alguém está pensando em tornar o WP "legível por agentes" via Markdown. É a mesma intuição que temos — um LLM lê Markdown melhor do que HTML serializado de blocos. A diferença: eles expõem o conteúdo existente; nós propomos gerar conteúdo novo respeitando a estrutura.

---

### Categoria 5 — Jetpack AI / Automattic
*O player mais relevante do ecossistema WP*

Jetpack tem um **AI Assistant** (feature paga do Jetpack) que opera dentro do editor Gutenberg. Funciona como um assistente inline — você seleciona um bloco, pede para reescrever, resumir, expandir. 

**O que ele não faz:** não entende o papel do bloco no contexto da página. Não sabe que o parágrafo selecionado é o "description" do hero, que tem um max de 200 chars e deve comunicar a proposta de valor em tom direto. Ele trata todo texto como texto genérico.

É um escritor sem contexto de layout. Útil, mas diferente.

---

## Análise do gap

### O que existe no mercado

```
CRIAR SITE COM AI          ESCREVER TEXTO COM AI        MODELAR CONTEÚDO
(Starter Templates,        (GetGenie, AI Engine,        (Contentful, Sanity,
 Wix AI, Framer AI)         Jetpack AI)                  Prismic, Storyblok)

↑ Acoplado: layout +       ↑ Desacoplado: texto         ↑ Separado do WP:
  conteúdo juntos,           livre, sem contexto           headless, API-first,
  one-shot, não iterável     de layout                     não integrado ao editor
```

### O que não existe

```
POPULAR LAYOUT EXISTENTE COM CONTEÚDO ESPECÍFICO DO NEGÓCIO

Um sistema que:
  - Opera sobre layouts já construídos (customizados, não templates genéricos)
  - Entende os constraints de cada slot (max_chars, count, style, papel)
  - Gera copy a partir do briefing do negócio
  - Aplica o resultado preservando a estrutura de blocos
  - É iterável: pode ser rodado múltiplas vezes (A/B, rebranding, multi-cliente)
  - Funciona com qualquer assistente de código, não apenas uma ferramenta específica
```

**Esse gap existe e não está sendo servido.**

---

## Por que o gap existe

**Razão técnica:** o Gutenberg armazena conteúdo e estrutura no mesmo lugar (`post_content`). Isso torna a separação entre "o que deve estar aqui" (schema) e "o que está aqui" (conteúdo) muito menos óbvia do que em sistemas headless. Não há um ORM, não há um content model nativo — há HTML comentado com JSON embutido.

**Razão de mercado:** o modelo de negócio dominante em AI + WordPress é "crie o site inteiro rapidamente". Starter Templates, Elementor AI, 10Web — todos focam no momento de criação, não na iteração. Isso é mais fácil de demonstrar em vídeo, mais fácil de vender. "Popule conteúdo em um layout existente" é uma necessidade de usuários avançados — agências, desenvolvedores, consultores que constroem layouts customizados para clientes.

**Razão de timing:** a categoria de "AI agents operando sobre CMS" está nascendo agora (2025-2026). As ferramentas que existem ainda são primitivas (0-1 stars no GitHub). A janela está aberta.

---

## Dimensão do mercado

### WordPress como plataforma

- **43%** da web roda WordPress (W3Techs, 2026)
- **835 mil** plugins no repositório oficial
- **302 plugins** retornados na busca por "artificial intelligence content" no WP.org (maio 2026)
- **1.165 plugins** para "ai content blocks"
- Mercado de plugins WordPress estimado em **$1.5B USD** (2024, WPBeginner)

### Segmento relevante: quem usaria o Content Schema

Não são os 43% da web. São:
- Agências que constroem sites customizados para múltiplos clientes
- Desenvolvedores freelance que entregam temas/layouts e precisam popular conteúdo
- Consultores de marketing que gerenciam landing pages de campanhas diferentes
- Empresas com múltiplos microsites no mesmo layout (franquias, filiais, campanhas sazonais)

Estimativa conservadora: **5-10% dos ~90.000 desenvolvedores/agências WP ativos** que trabalham com FSE e block themes. Isso é 4.500 a 9.000 usuários potenciais apenas no segmento técnico, antes de considerar usuários finais (clientes de agências que querem autonomia para atualizar copy).

### Benchmark de tração para referência

| Plugin | Installs | Tempo no mercado | Categoria |
|--------|----------|-----------------|----------|
| GetGenie | 80.000 | ~2 anos | AI content genérico |
| AI Engine | 100.000 | ~2 anos | AI framework WP |
| Starter Templates | 2.000.000 | ~6 anos | AI website builder |

GetGenie e AI Engine atingiram 80-100k installs em ~2 anos sem resolver o gap específico que estamos mapeando. Um produto que resolve o gap de forma clara tem potencial de tração equivalente ou superior no segmento técnico.

---

## Análise competitiva direta

### Por que Starter Templates não resolve

Starter Templates é o único player que faz algo parecido. Mas:

1. **O layout pertence ao template, não ao usuário.** Você não pode pegar um layout que um designer construiu e populá-lo. Você precisa escolher entre os templates deles.

2. **É one-shot, não iterável.** Você gera uma vez na criação. Não há como voltar e dizer "meu negócio mudou de posicionamento, regenere a copy mantendo o layout".

3. **Sem constraints explícitos.** Não há documentação de "o headline aceita no máximo X chars" ou "a lista tem exatamente 3 itens". O AI gera e você conserta manualmente o que não coube.

4. **Vendor lock-in total.** O layout e o conteúdo são inseparáveis no produto deles. Você não pode exportar o schema e usar com outro assistente.

### Por que Jetpack AI não resolve

Jetpack AI opera bloco a bloco, sem visão da página como sistema. É um escritor que não sabe para que serve o texto que está gerando — se é um headline de hero ou um rodapé de privacidade, o tratamento é o mesmo.

### Por que os headless CMS não resolvem

Contentful e Sanity têm o modelo conceitual correto (content schema com slots tipados). Mas são arquiteturas completamente diferentes do WordPress — não há como usar isso diretamente num site WP/Gutenberg sem migrar toda a stack.

---

## Avaliação honesta do que construímos

### O que é genuinamente novo

1. **A abstração "Content Schema para Block Themes"** — separar o schema de conteúdo (slots + constraints) da estrutura de blocos (HTML comentado) é uma ideia que não existe em nenhum produto encontrado. É uma ponte entre o mundo do headless content modeling e o mundo monolítico do Gutenberg.

2. **Layout-awareness explícita** — o conceito de que um slot tem `max_chars`, `count`, `style` derivados do layout da página, não de um template genérico. O schema documenta *por que* o constraint existe ("o bento grid tem exatamente 4 cards porque o CSS implementa grid-column: span 8 e span 4 alternados").

3. **Portabilidade entre assistentes** — o formato Markdown + frontmatter funciona com qualquer LLM. Não é um produto, é um protocolo. Isso é diferente de tudo no mercado, onde cada solução é um walled garden.

### O que é derivado (não original)

1. **A ideia de content schema com slots** vem dos headless CMS (Contentful/Sanity). Não inventamos — portamos o conceito para um contexto onde não existia.

2. **O formato Markdown + frontmatter** é uma convenção já estabelecida (Jekyll, Hugo, Astro usam isso para content). Aplicamos ao WordPress.

3. **A skill de export via WP-CLI** é uma operação direta, sem nada sofisticado. Qualquer desenvolvedor intermediário conseguiria implementar.

### O que ainda é frágil

1. **A skill `apply-content`** — substituir texto em `post_content` sem invalidar blocos é tecnicamente delicado. Não está resolvido de forma robusta ainda.

2. **Geração do schema a partir de um layout arbitrário** — inferir os constraints de um layout que o assistente nunca viu (max_chars de cada campo, papel de cada seção) ainda exige julgamento humano ou contexto muito rico.

3. **Escala** — o sistema funciona bem para landing pages com seções bem definidas. Para blogs com post types variados, stores com centenas de produtos, a complexidade cresce rápido.

---

## Veredicto

### É interessante? Sim.

O gap existe. Não há produto que faça exatamente isso. O timing é favorável — AI agents para CMS são uma categoria nascente em 2025-2026 e o WordPress, por ser 43% da web, vai atrair atenção crescente.

### Existe mercado? Sim, mas segmentado.

Não é um mercado de massa. É um mercado de **usuários técnicos avançados** — desenvolvedores, agências, consultores — que constroem layouts customizados e precisam populá-los eficientemente para múltiplos clientes ou múltiplas campanhas. Esse segmento é menor que o mercado de "create a website in 5 minutes", mas tem maior disposição a pagar e maior capacidade de adoção de ferramentas técnicas.

### A janela de oportunidade é real?

Sim, por dois anos no máximo. Starter Templates, Elementor e os grandes players vão eventualmente adicionar "populate existing layout with AI" como feature. Quando isso acontecer, o diferencial de portabilidade (funciona com qualquer assistente) e de transparência (constraints explícitos, schema auditável) vai ser o diferenciador. Mas a janela para estabelecer o protocolo como padrão antes que os walled gardens tomem conta é limitada.

### O que vale fazer agora

1. **Usar pessoalmente** — o caso de uso imediato (você com outro assistente) já funciona. Valor comprovado hoje, zero overhead.

2. **Validar a skill `apply-content`** de forma robusta — é o elo fraco. Quando funcionar de forma confiável, o fluxo completo vira demonstrável.

3. **Não construir produto ainda** — a abstração está boa, mas a execução técnica da skill de aplicação ainda precisa maturar. Produto prematuro aqui seria ruim.

4. **Documentar o protocolo publicamente quando estiver robusto** — um post técnico sobre "Content Schema for Block Themes" no Make WordPress ou num blog técnico pode estabelecer a nomenclatura antes que os grandes players nomeiem a categoria de outra forma.

---

*Pesquisa realizada em 2026-05-19. Fontes: WordPress.org Plugin API (302+ resultados de busca AI), GitHub Search API, análise direta de produtos Starter Templates, Jetpack AI, GetGenie, AI Engine, Elementor AI, Contentful, Sanity.*