# FlowDoc Builder

Ferramenta web para criar e visualizar documentação HTML de jornadas de dados a partir de um único arquivo `config.md`.

## Para que serve

O FlowDoc Builder converte um documento Markdown estruturado em uma página de documentação interativa, com abas, jornadas de fluxo, payloads recolhíveis e glossário. O objetivo é registrar arquiteturas, contratos de API e fluxos operacionais em um formato fácil de compartilhar.

## Como funciona

O builder lê um `config.md` dividido em seções:

| Seção | Função |
|---|---|
| `# Título` (1ª seção) | Header da página — título, serviço, endpoint e descrição |
| `# Atores` (2ª seção livre) | Grupos e participantes do fluxo |
| `# Tabs` | Abas de jornadas e catálogos de referência |
| `# Payloads` | JSONs centralizados, referenciados pelos passos |
| `# Glossário` | Termos e definições no formato `chave: valor` |

## Uso

1. Abra o `index.html` diretamente no navegador — não precisa de servidor.
2. Na aba **Guia**, leia a sintaxe aceita e veja um exemplo pronto.
3. Na aba **Operação**, edite o `config.md` inline ou importe um arquivo `.md`.
4. Clique em **Gerar preview** para validar a renderização.
5. Na aba **Preview**, use **Copiar snippet da wiki** para obter o fragmento HTML pronto para publicação, ou exporte o HTML completo pelas opções secundárias.

## Saída

O builder gera dois formatos:

- **Snippet** — fragmento com `<style>`, markup e `<script>`, sem `<html>`, `<head>` nem `<body>`. Ideal para wikis e plataformas que injetam HTML diretamente.
- **HTML completo** — documento standalone para ambientes que precisem de um arquivo inteiro.

## Limitações

- Entrada sempre em documento único (sem múltiplos arquivos ou pastas `tabs/` / `payloads/`).
- Payloads precisam de bloco ` ```json ` ou ` ```jsonc ` para serem parseados.
- Não suporta referências externas via `> file:` em tabs ou payloads.
