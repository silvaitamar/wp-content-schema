# Como contribuir com o wp-content-schema

Obrigado pelo interesse. O projeto está em fase inicial — contribuições que validem, ampliem ou testem o protocolo são as mais valiosas agora.

---

## O que é mais útil hoje

### 1. Novos schemas para layouts comuns

O protocolo só é útil se houver schemas disponíveis. Layouts prioritários:

- `blog-homepage` — post em destaque, grid de posts recentes, newsletter
- `about-page` — hero, equipe, valores, história, CTA
- `pricing-page` — header, tabela de planos, FAQ, CTA
- `woocommerce-product` — hero do produto, features, avaliações, add-to-cart
- `portfolio-item` — visão geral do projeto, desafio, solução, resultados, CTA

Para contribuir com um schema:

1. Faça um fork do repositório
2. Crie `schema/<layout-slug>.md` seguindo o formato em `docs/FORMAT.md`
3. Adicione um exemplo real em `examples/<nome-descritivo>.md`
4. Abra um pull request com uma breve descrição do layout

### 2. Exemplos do mundo real

Instâncias preenchidas mostrando o protocolo funcionando em sites reais são mais convincentes do que qualquer documentação. Sanitize dados pessoais antes de commitar.

Localização do arquivo: `examples/<nome-descritivo>.md`

### 3. Correções e esclarecimentos no FORMAT.md

Se encontrar ambiguidade, casos de borda ou erros na especificação do formato, abra uma issue ou envie um PR diretamente.

### 4. Instruções para outros ambientes

Se você usou o protocolo com uma ferramenta não coberta em `docs/PORTABILITY.md` (n8n, LangChain, um agente customizado, uma IDE específica), documente.

---

## Regras de formato para schemas

- Use `content-schema/v1` no campo `schema` do frontmatter
- Todo slot deve ter `type`, `required` e pelo menos um constraint
- Inclua uma string `role` para cada seção — é o que ensina o assistente de IA qual é o papel da seção
- Notas no body (blockquotes `>`) devem explicar *por que* um constraint existe, não apenas *o que* ele é

---

## Abrindo issues

Use issues para:
- Bugs na especificação do formato (regras ambíguas, contradições)
- Solicitações de novos tipos de slot ou de constraint
- Dúvidas sobre uso do protocolo em um ambiente específico

Não é adequado para issues:
- "Gere um schema para o meu site" — isso é um caso de uso, não um bug
- Dúvidas gerais sobre WordPress

---

## Conduta

Seja direto e específico. Este é um projeto técnico — precisão importa mais que formalidade. Dito isso, respeite o tempo das pessoas ao revisar contribuições.
