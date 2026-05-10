# Changelog

Todas as mudanças notáveis neste projeto serão documentadas neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/),
e este projeto adere ao [Semantic Versioning](https://semver.org/lang/pt-BR/).

## [Não Lançado]

### Em Desenvolvimento
- Melhorias na documentação
- Novos exemplos práticos

## [1.0.0] - 2026-05-09

### Adicionado
- **Skill obsidian-cli**: Interação com Obsidian via linha de comando
  - Comandos para criar, ler, editar e buscar notas
  - Gerenciamento de tarefas e propriedades
  - Suporte para desenvolvimento de plugins
  - Comandos de debug e inspeção
  
- **Skill obsidian-markdown**: Sintaxe Obsidian Flavored Markdown
  - Wikilinks e embeds
  - Callouts com múltiplos tipos
  - Properties (frontmatter)
  - Tags inline e aninhadas
  - Comentários ocultos
  - Suporte para Math LaTeX e Mermaid
  - Documentação de referência completa:
    - CALLOUTS.md - Todos os tipos de callouts
    - EMBEDS.md - Tipos de embeds suportados
    - PROPERTIES.md - Propriedades e frontmatter

- **Skill obsidian-bases**: Visualizações tipo banco de dados
  - Filtros avançados (AND/OR/NOT)
  - Fórmulas calculadas
  - Múltiplas visualizações (Tabela, Cards, Lista, Mapa)
  - Sumários e agregações
  - Documentação de referência:
    - FUNCTIONS_REFERENCE.md - Referência completa de funções

- **Skill json-canvas**: Criação de quadros visuais
  - Nós de texto, arquivo, link e grupo
  - Conexões direcionais com labels
  - Cores e estilos customizados
  - Validação de IDs e referências
  - Documentação de referência:
    - EXAMPLES.md - Exemplos completos de canvas

- **Skill defuddle**: Extração de conteúdo web
  - Conversão de HTML para Markdown limpo
  - Remoção automática de elementos desnecessários
  - Economia de tokens

- **Documentação**:
  - README.md completo em português
  - Guia de instalação com múltiplas opções
  - Exemplos práticos para cada skill
  - Seção de recursos adicionais
  - CONTRIBUTING.md com diretrizes detalhadas
  - Templates para issues e PRs
  - Padrões de código e documentação
  - LICENSE MIT
  - .gitignore configurado

### Estrutura
- Organização modular de skills
- Documentação de referência separada
- Exemplos práticos em cada skill
- Validação e checklists

## Tipos de Mudanças

- `Adicionado` para novas funcionalidades
- `Modificado` para mudanças em funcionalidades existentes
- `Descontinuado` para funcionalidades que serão removidas
- `Removido` para funcionalidades removidas
- `Corrigido` para correções de bugs
- `Segurança` para vulnerabilidades corrigidas

## Links de Comparação

[Não Lançado]: https://github.com/inz-brasil/obsidian-inz/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/inz-brasil/obsidian-inz/releases/tag/v1.0.0
