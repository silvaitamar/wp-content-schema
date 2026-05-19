---
schema: content-schema/v1
layout: single-product-lead-capture
page_type: landing-page
language: pt-BR

# Descrição do layout
# Página de captura de leads para produto digital único (ebook, curso, guia).
# 6 seções em sequência: Hero → Problem → Benefits → Contents → Author → CTA.
# Dois formulários de captura de e-mail: um no Hero, um no CTA final.
# Header fixo com 3 links de âncora + botão CTA.
# Footer simples com marca, copyright, 3 links e ícones decorativos.

sections:

  header:
    role: "Barra de navegação fixa. Visível em toda a página. Orienta o usuário pelas seções e direciona para o formulário principal."
    slots:
      brand:          { type: text,         max_chars: 20,  style: any,                  required: true }
      nav_link_1:     { type: text,         max_chars: 15,  style: sentence,             required: true }
      nav_link_2:     { type: text,         max_chars: 15,  style: sentence,             required: true }
      nav_link_3:     { type: text,         max_chars: 15,  style: sentence,             required: true }
      header_cta:     { type: button_label, max_chars: 20,  style: any,                  required: true }

  hero:
    role: "Primeira dobra. Objetivo único: capturar e-mail imediatamente. Deve comunicar a proposta de valor em menos de 5 segundos. Sem rodeios, sem contexto extra."
    slots:
      badge:          { type: text,         max_chars: 35,  style: eyebrow,              required: true }
      headline_l1:    { type: text,         max_chars: 22,  style: uppercase-noun,       required: true }
      headline_l2:    { type: text,         max_chars: 22,  style: uppercase-noun,       required: true }
      headline_l3:    { type: text,         max_chars: 30,  style: uppercase-noun, html_em: 1, required: true }
      description:    { type: paragraph,    max_chars: 200, style: sentence,             required: true }
      bullet_1:       { type: text,         max_chars: 65,  style: sentence,             required: true }
      bullet_2:       { type: text,         max_chars: 65,  style: sentence,             required: true }
      bullet_3:       { type: text,         max_chars: 65,  style: sentence,             required: true }
      form_placeholder: { type: text,       max_chars: 30,  style: uppercase-noun,       required: true }
      form_cta:       { type: button_label, max_chars: 28,  style: uppercase-imperative, required: true }

  problem:
    role: "Agitar a dor. Mostrar por que o status quo é um problema. O usuário deve se reconhecer nos problemas listados. Não vender ainda — validar a frustração."
    slots:
      eyebrow:        { type: text,         max_chars: 30,  style: eyebrow,              required: true }
      headline:       { type: text,         max_chars: 80,  style: sentence, html_em: 1, required: true }
      problem_1_title:{ type: text,         max_chars: 35,  style: uppercase-noun,       required: true }
      problem_1_desc: { type: paragraph,    max_chars: 130, style: sentence,             required: true }
      problem_2_title:{ type: text,         max_chars: 35,  style: uppercase-noun,       required: true }
      problem_2_desc: { type: paragraph,    max_chars: 130, style: sentence,             required: true }
      problem_3_title:{ type: text,         max_chars: 35,  style: uppercase-noun,       required: true }
      problem_3_desc: { type: paragraph,    max_chars: 130, style: sentence,             required: true }

  benefits:
    role: "Apresentar as vantagens do produto/solução de forma visual (bento grid). Layout 2 cards largos + 2 cards estreitos. Transição de dor para esperança."
    slots:
      eyebrow:        { type: paragraph,    max_chars: 90,  style: sentence,             required: true }
      headline_l1:    { type: text,         max_chars: 18,  style: uppercase-noun,       required: true }
      headline_l2:    { type: text,         max_chars: 18,  style: uppercase-noun,       required: true }
      card_1_title:   { type: text,         max_chars: 28,  style: sentence,             required: true }
      card_1_desc:    { type: paragraph,    max_chars: 150, style: sentence,             required: true }
      card_2_title:   { type: text,         max_chars: 28,  style: sentence,             required: true }
      card_2_desc:    { type: paragraph,    max_chars: 120, style: sentence,             required: true }
      card_3_title:   { type: text,         max_chars: 28,  style: sentence,             required: true }
      card_3_desc:    { type: paragraph,    max_chars: 120, style: sentence,             required: true }
      card_4_title:   { type: text,         max_chars: 28,  style: sentence,             required: true }
      card_4_desc:    { type: paragraph,    max_chars: 150, style: sentence,             required: true }

  contents:
    role: "Revelar o conteúdo do produto. Reduzir objeções sobre o que o usuário receberá. Os módulos devem ser específicos o suficiente para criar desejo, genéricos o suficiente para não spoilar."
    slots:
      headline_l1:    { type: text,         max_chars: 22,  style: uppercase-noun,       required: true }
      headline_l2:    { type: text,         max_chars: 18,  style: uppercase-noun, html_em: 1, required: true }
      module_1_title: { type: text,         max_chars: 55,  style: sentence,             required: true }
      module_1_desc:  { type: paragraph,    max_chars: 120, style: sentence,             required: true }
      module_2_title: { type: text,         max_chars: 55,  style: sentence,             required: true }
      module_2_desc:  { type: paragraph,    max_chars: 120, style: sentence,             required: true }
      module_3_title: { type: text,         max_chars: 55,  style: sentence,             required: true }
      module_3_desc:  { type: paragraph,    max_chars: 120, style: sentence,             required: true }
      module_4_title: { type: text,         max_chars: 55,  style: sentence,             required: true }
      module_4_desc:  { type: paragraph,    max_chars: 120, style: sentence,             required: true }

  author:
    role: "Construir autoridade e confiança. Humanizar a oferta. O usuário precisa saber quem está por trás do produto antes de converter. Bio deve ser específica, não genérica."
    slots:
      eyebrow:        { type: text,         max_chars: 25,  style: eyebrow,              required: true }
      headline_l1:    { type: text,         max_chars: 18,  style: uppercase-noun,       required: true }
      headline_l2:    { type: text,         max_chars: 18,  style: uppercase-noun,       required: true }
      bio:            { type: paragraph,    max_chars: 400, min_sentences: 3, max_sentences: 5, style: sentence, required: true }

  cta:
    role: "Última chance de conversão. Fundo invertido (cor primária), máximo impacto visual. Tom: urgência real, não artificial. A prova social (número de inscritos) deve ser real ou estimada de forma conservadora."
    slots:
      headline_l1:    { type: text,         max_chars: 20,  style: uppercase-noun,       required: true }
      headline_l2:    { type: text,         max_chars: 20,  style: uppercase-noun, html_em: 1, required: true }
      social_proof:   { type: text,         max_chars: 50,  style: sentence,             required: true }
      form_placeholder: { type: text,       max_chars: 30,  style: uppercase-noun,       required: true }
      form_cta:       { type: button_label, max_chars: 28,  style: uppercase-imperative, required: true }
      privacy_note:   { type: text,         max_chars: 100, style: sentence,             required: true }

  footer:
    role: "Fechamento da página. Marca, direitos, links legais obrigatórios."
    slots:
      brand:          { type: text,         max_chars: 20,  style: any,                  required: true }
      copyright:      { type: text,         max_chars: 60,  style: sentence,             required: true }
      footer_link_1:  { type: text,         max_chars: 15,  style: sentence,             required: true }
      footer_link_2:  { type: text,         max_chars: 15,  style: sentence,             required: true }
      footer_link_3:  { type: text,         max_chars: 15,  style: sentence,             required: true }
---

<!-- INSTRUÇÕES PARA O ASSISTENTE QUE LER ESTE ARQUIVO
     ────────────────────────────────────────────────────
     Este é o template do layout "single-product-lead-capture".
     Os {{slots}} abaixo estão VAZIOS — você deve preenchê-los
     com base no briefing do negócio fornecido pelo usuário.

     ANTES de devolver o output:
     1. Verifique max_chars de cada slot
     2. Verifique count de listas (bullets: exatamente 3, problems: exatamente 3,
        cards: exatamente 4, modules: exatamente 4)
     3. Verifique style de CTAs (uppercase + verbo imperativo)
     4. Reporte qualquer violação antes de devolver

     SOBRE OS ÍCONES DOS CARDS BENTO:
     Cada card tem um ícone SVG. Os ícones disponíveis no tema são:
     bolt, key, search, palette, language, public, terminal, code,
     alternate_email, share, person.
     Se sugerir troca de ícone, usar um desses nomes.
     Os ícones atuais (bolt, key, search, palette) não precisam ser trocados.
     ──────────────────────────────────────────────────────────────────── -->

---

## header
> Barra de navegação fixa. Os 3 nav links são âncoras para seções da página.
> O CTA do header leva ao formulário final (seção CTA).

**brand** `{{brand}}`
**nav_link_1** `{{nav_link_1}}`
**nav_link_2** `{{nav_link_2}}`
**nav_link_3** `{{nav_link_3}}`
**header_cta** `{{header_cta}}`

---

## hero
> Primeira dobra. Proposta de valor em 3 linhas. Formulário inline.
> O headline tem 3 linhas separadas — cada uma é um slot independente.
> headline_l3 aceita um `<em>palavra</em>` para destaque visual (máx. 1).

**badge** `{{badge}}`
**headline** `{{headline_l1}}` / `{{headline_l2}}` / `{{headline_l3}}`
**description** `{{description}}`
**bullets** `{{bullet_1}}` / `{{bullet_2}}` / `{{bullet_3}}`
> Exatamente 3 bullets. Cada um é uma linha de benefício concreto e direto.

**form_placeholder** `{{form_placeholder}}`
**form_cta** `{{form_cta}}`

---

## problem
> Agitar a dor. 3 problemas específicos que o público-alvo reconhece.
> O headline pode conter uma palavra em `<em>` (máx. 1) para ênfase.
> Cada problema: título curto + descrição de 1–2 frases causando urgência.

**eyebrow** `{{eyebrow}}`
**headline** `{{headline}}`
**problem_1** `{{problem_1_title}}` — `{{problem_1_desc}}`
**problem_2** `{{problem_2_title}}` — `{{problem_2_desc}}`
**problem_3** `{{problem_3_title}}` — `{{problem_3_desc}}`

---

## benefits
> 4 cards em bento grid. Layout: largo / estreito / estreito / largo.
> Cards 1 e 4 são largos (mais espaço para descrição).
> Cards 2 e 3 são estreitos (descrição mais curta).
> headline_l2 recebe destaque visual — idealmente o conceito central do produto.

**eyebrow** `{{eyebrow}}`
**headline** `{{headline_l1}}` / `{{headline_l2}}`
> headline_l2 aparece em cor de destaque. Escolher palavra/frase de impacto.

**card_1** (largo) `{{card_1_title}}` — `{{card_1_desc}}`
**card_2** (estreito) `{{card_2_title}}` — `{{card_2_desc}}`
**card_3** (estreito) `{{card_3_title}}` — `{{card_3_desc}}`
**card_4** (largo) `{{card_4_title}}` — `{{card_4_desc}}`

---

## contents
> 4 módulos numerados (01–04). Os números são visuais — gerados pelo CSS.
> headline_l2 recebe ênfase visual via `<em>` (máx. 1).
> Módulos devem ser específicos o suficiente para criar desejo.

**headline** `{{headline_l1}}` / `{{headline_l2}}`
**module_1** `{{module_1_title}}` — `{{module_1_desc}}`
**module_2** `{{module_2_title}}` — `{{module_2_desc}}`
**module_3** `{{module_3_title}}` — `{{module_3_desc}}`
**module_4** `{{module_4_title}}` — `{{module_4_desc}}`

---

## author
> Autoridade e confiança. Bio deve ser específica: anos de experiência,
> resultados concretos, metodologia ou abordagem própria.
> headline_l2 tem ponto final intencional no design atual.

**eyebrow** `{{eyebrow}}`
**headline** `{{headline_l1}}` / `{{headline_l2}}`
**bio** `{{bio}}`

---

## cta
> Conversão final. Fundo azul (cor primária) — visual invertido.
> headline_l2 aparece em cor clara sobre o fundo azul.
> social_proof deve ser um número real ou conservadoramente estimado.
> privacy_note é legalmente recomendada — não remover.

**headline** `{{headline_l1}}` / `{{headline_l2}}`
**social_proof** `{{social_proof}}`
**form_placeholder** `{{form_placeholder}}`
**form_cta** `{{form_cta}}`
**privacy_note** `{{privacy_note}}`

---

## footer
> Fechamento. Links de privacidade e termos são obrigatórios legalmente.
> copyright deve incluir o ano atual.

**brand** `{{brand}}`
**copyright** `{{copyright}}`
**footer_link_1** `{{footer_link_1}}`
**footer_link_2** `{{footer_link_2}}`
**footer_link_3** `{{footer_link_3}}`