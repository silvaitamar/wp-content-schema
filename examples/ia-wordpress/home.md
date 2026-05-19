<!--
  Example: IA + WordPress — Home (landing page)
  Layout: single-product-lead-capture
  Site: ia-wordpress (local WordPress Studio site)
  Exported: 2026-05-19

  This is a real-world filled instance of the single-product-lead-capture schema.
  It shows the protocol working on an actual page built with the Digital Vanguard
  block theme as part of the GutenLab project.

  The content has been sanitized — no personal data, no real email addresses.
  The business (IA + WordPress) is a real product: a guide on using AI with WordPress.
-->
---
schema: content-schema/v1
layout: single-product-lead-capture
page_type: landing-page
language: pt-BR
instance:
  site: ia-wordpress
  page_id: 5
  page_slug: home
  exported_at: 2026-05-19
  theme: digital-vanguard
  version: "0.2.0"

# Para o assistente que receber este arquivo:
# ─────────────────────────────────────────────────────────────────
# Este é o conteúdo atual da landing page "IA + WordPress".
# Os slots estão preenchidos com o texto publicado hoje.
#
# Para propor melhorias de copy:
#   - Substitua o conteúdo de qualquer slot
#   - Respeite os limites de caracteres indicados nos comentários
#   - Não altere os nomes dos slots nem a estrutura do arquivo
#   - Não adicione nem remova slots
#   - Slots com ★ são os mais críticos para conversão
#
# Para aplicar o conteúdo revisado no site:
#   - Devolva este arquivo com os slots alterados
#   - O Studio Code vai validar e aplicar automaticamente
# ─────────────────────────────────────────────────────────────────
---

## header
> Barra fixa. 3 âncoras de navegação + 1 botão CTA para o formulário final.

**brand** `IA+WordPress`
**nav_link_1** `Benefícios`
**nav_link_2** `Conteúdo`
**nav_link_3** `Autor`
**header_cta** `Lista VIP`

---

## hero ★
> Primeira dobra. O que o usuário vê sem rolar. Máxima importância.
> max: badge 35 · headline por linha 22/22/30 · description 200 · bullet 65 · cta 28

**badge** `The Future is Here`
> ⚠ Texto em inglês numa página em português. Intencional ou traduzir?

**headline** `CRIE SITES` / `PROFISSIONAIS` / `COM <em>IA</em> + WP`
> headline_l3: a palavra "IA" está em <em> (itálico + cor de destaque). Preservar a marcação.

**description** `Use IA para acelerar o desenvolvimento e construa sobre a plataforma que sustenta mais de 40% da web. O guia definitivo para produtividade extrema.`

**bullets**
- `Desenvolvimento 10x mais rápido com prompts otimizados`
- `Estruturas de SEO geradas por IA no núcleo do WP`
- `Independência de plataformas "fechadas" e caras`
> Exatamente 3 itens. Não adicionar nem remover.

**form_placeholder** `SEU MELHOR E-MAIL`
**form_cta** `ENTRAR NA LISTA VIP` ★

---

## problem
> Agita a dor. 3 problemas que o público reconhece.
> max: eyebrow 30 · headline 80 · título do problema 35 · desc 130

**eyebrow** `O Desafio Atual`
**headline** `Por que não confiar apenas em plataformas IA <em>"fechadas"</em>?`
> A palavra "fechadas" está em <em>. Preservar se mantiver a mesma estrutura de pergunta.

**problem_1** `Aprisionamento Tecnológico` — `Plataformas SaaS de IA limitam sua liberdade. Se eles mudam o preço ou as regras, seu site está em risco.`
**problem_2** `Fragilidade Estrutural` — `Novas ferramentas surgem e desaparecem. WordPress existe há 20 anos e continuará evoluindo com você.`
**problem_3** `Custos Escaláveis` — `Taxas mensais de construtores de IA podem sufocar seu lucro. Com WP, você tem propriedade total dos dados.`
> Exatamente 3 problemas. Não adicionar nem remover.

---

## benefits
> 4 cards visuais (bento grid). Cards 1 e 4 são largos, 2 e 3 estreitos.
> max: eyebrow 90 · headline por linha 18 · título do card 28 · desc largo 150 · desc estreito 120

**eyebrow** `Vantagens que colocam você à frente da concorrência tradicional.`
**headline** `VANTAGENS` / `ESTRATÉGICAS`
> headline_l2 ("ESTRATÉGICAS") aparece em cor de destaque. Trocar por palavra de impacto se revisar.

**card_1** (largo) `Velocidade Imbatível` — `Gere layouts, blocos e conteúdos inteiros em segundos usando fluxos de trabalho de IA personalizados e integrados ao core do WP.`
**card_2** (estreito) `Propriedade Total` — `Seus dados, seu código, seu servidor. Controle total sem depender de APIs de terceiros.`
**card_3** (estreito) `SEO Otimizado` — `Combine a expertise em SEO do WordPress com a geração de semântica rica da IA.`
**card_4** (largo) `Customização Sem Limites` — `A IA escreve o código CSS e PHP para você; o WordPress o executa com segurança e precisão em qualquer escala.`
> Exatamente 4 cards nesta ordem (largo/estreito/estreito/largo). Não reordenar.

---

## contents
> Revela o conteúdo do produto. 4 módulos numerados.
> max: headline por linha 22/18 · título do módulo 55 · desc 120

**headline** `O QUE VOCÊ VAI` / `<em>APRENDER</em>`
> headline_l2 ("APRENDER") está em <em>. Preservar ou adaptar com outra palavra em destaque.

**module_1** `Fundamentos do WordPress na Era IA` — `Como preparar sua estrutura para receber automações inteligentes de forma profissional.`
**module_2** `Engenharia de Prompt para Devs WP` — `Técnicas avançadas para gerar código limpo, funcional e pronto para produção.`
**module_3** `Automação de Conteúdo e SEO` — `Criando calendários editoriais e estruturas semânticas que dominam o Google.`
**module_4** `Segurança e Ética no Uso de IA` — `Como evitar plágio e garantir a integridade total dos seus dados e código.`
> Exatamente 4 módulos. Os números (01–04) são visuais — gerados pelo layout.

---

## author
> Autoridade. Bio é o principal texto de confiança da página.
> max: eyebrow 25 · headline por linha 18 · bio 400 (3–5 frases)

**eyebrow** `O Especialista`
**headline** `SOBRE O` / `CRIADOR.`
> O ponto final em "CRIADOR." é intencional no design.

**bio** `Especialista em desenvolvimento WordPress há mais de 10 anos e entusiasta de IA aplicada. Já ajudou centenas de desenvolvedores a saírem do "padrão" e alcançarem níveis de produtividade que pareciam impossíveis. Criador da metodologia IA + WordPress, focada em resultados reais e soberania digital.`
> ⚠ "centenas de desenvolvedores" é vago. Fortalecer com número real se disponível.
> ⚠ "há mais de 10 anos" — verificar precisão.

---

## cta ★
> Conversão final. Fundo azul invertido. Máximo impacto.
> max: headline por linha 20 · social_proof 50 · form_placeholder 30 · form_cta 28 · privacy_note 100

**headline** `PRONTO PARA O` / `<em>FUTURO</em> DA WEB?`
> headline_l2: "FUTURO" está em <em> com cor clara sobre o fundo azul.

**social_proof** `Junte-se a 5.000+ profissionais hoje.`
> ⚠ 5.000+ é estimado. Atualizar com número real quando disponível.

**form_placeholder** `SEU MELHOR E-MAIL`
**form_cta** `GARANTIR ACESSO →` ★
**privacy_note** `Ao se inscrever, você concorda com nossos termos e política de privacidade.`

---

## footer
> Fechamento. Links de privacidade e termos são obrigatórios.
> max: brand 20 · copyright 60 · links 15

**brand** `IA+WordPress`
**copyright** `© 2025 IA + WordPress. Design for Sovereignty.`
> ⚠ "Design for Sovereignty" está em inglês. Intencional (posicionamento de marca) ou traduzir?
> ⚠ Ano fixo em "2025" — atualizar para 2026.

**footer_link_1** `Privacidade`
**footer_link_2** `Termos`
**footer_link_3** `Contato`
