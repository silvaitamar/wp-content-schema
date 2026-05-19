# src/

Futuro espaço para implementações programáticas do protocolo Content Schema.

## Planejado

### v0.2 — WP-CLI command

Pacote Composer que registra dois comandos WP-CLI:

```bash
# Exportar uma página como Content Schema
wp content-schema export <page_id> [--layout=<layout>] [--output=<arquivo>]

# Aplicar uma instância preenchida de volta na página
wp content-schema apply <arquivo> [--page_id=<id>] [--dry-run] [--diff]
```

**Comportamento do `export`:**
1. Ler o `post_content` da página indicada
2. Detectar ou receber o slug do layout
3. Carregar o schema correspondente de `schema/<layout>.md`
4. Mapear cada nó de texto na árvore de blocos para seu slot
5. Gravar a instância preenchida em `--output` (padrão: `instances/<site>-<slug>.md`)

**Comportamento do `apply`:**
1. Parsear a instância preenchida slot a slot
2. Carregar o `post_content` atual
3. Validar cada slot contra os constraints do frontmatter — reportar violações
4. Substituir o texto na árvore de blocos (atributos JSON e HTML renderizado)
5. Atualizar o post via `wp post update`
6. Opcionalmente exibir um `--diff` do que mudou

### v1.0 — Plugin WordPress

Plugin leve adicionando:
- Tela no wp-admin: Gerenciador de Schemas (listar schemas, editar slots, visualizar instâncias)
- Integração na sidebar de blocos: painel "Content Schema" mostrando o slot do bloco selecionado
- Exportação e aplicação com um clique, com preview de diff antes de publicar
- Endpoint REST para uso headless

---

## Contribuindo com código

Se quiser começar o pacote WP-CLI antes da implementação oficial, abra uma issue para alinhar. A interface acima é a API alvo — detalhes de implementação estão abertos para discussão.

Requisitos para qualquer contribuição de código em `src/`:
- PHP 7.4+
- WordPress Coding Standards (WPCS)
- Sem dependências externas além do core do WP e do framework WP-CLI
