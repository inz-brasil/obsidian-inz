# 🧠 Obsidian Skills para Kiro AI

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?logo=obsidian&logoColor=white)](https://obsidian.md)
[![Kiro AI](https://img.shields.io/badge/Kiro-AI-blue)](https://kiro.ai)

Coleção de skills especializadas para trabalhar com Obsidian através do Kiro AI. Estas skills fornecem contexto e instruções detalhadas para criar, editar e gerenciar conteúdo no Obsidian de forma eficiente.

## 📋 Índice

- [O que são Skills?](#o-que-são-skills)
- [Skills Disponíveis](#skills-disponíveis)
- [Instalação](#instalação)
- [Como Usar](#como-usar)
- [Documentação Detalhada](#documentação-detalhada)
- [Exemplos de Uso](#exemplos-de-uso)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

## 🎯 O que são Skills?

Skills são pacotes de conhecimento especializado que o Kiro AI carrega sob demanda. Quando você ativa uma skill, o Kiro recebe instruções detalhadas, sintaxe, melhores práticas e exemplos específicos para aquela funcionalidade.

**Benefícios:**
- ✅ Contexto especializado sem sobrecarregar a memória
- ✅ Instruções sempre atualizadas e consistentes
- ✅ Redução de erros através de validações e checklists
- ✅ Exemplos práticos e casos de uso reais

## 📦 Skills Disponíveis

### 1. 🖥️ Obsidian CLI
Interaja com o Obsidian através da linha de comando.

**Principais recursos:**
- Criar, ler, editar e buscar notas
- Gerenciar tarefas e propriedades
- Desenvolver e debugar plugins
- Executar JavaScript no contexto do app
- Capturar screenshots e inspecionar DOM

**Quando usar:** Automações, scripts, desenvolvimento de plugins, operações em lote.

---

### 2. 📝 Obsidian Markdown
Crie e edite arquivos com Obsidian Flavored Markdown.

**Principais recursos:**
- Wikilinks: `[[Nota]]` e `[[Nota|Texto]]`
- Embeds: `![[Nota]]` e `![[imagem.png]]`
- Callouts: `> [!note]` com tipos variados
- Properties (frontmatter YAML)
- Tags inline e aninhadas
- Comentários ocultos: `%%texto%%`
- Math LaTeX e diagramas Mermaid

**Quando usar:** Criação de notas, documentação, wikis pessoais, zettelkasten.

---

### 3. 📊 Obsidian Bases
Crie visualizações tipo banco de dados das suas notas (arquivos `.base`).

**Principais recursos:**
- Filtros avançados (AND/OR/NOT)
- Fórmulas calculadas
- Múltiplas visualizações (Tabela, Cards, Lista, Mapa)
- Sumários e agregações
- Agrupamento e ordenação
- Propriedades de arquivo e customizadas

**Quando usar:** Rastreamento de tarefas, listas de leitura, dashboards, índices dinâmicos.

---

### 4. 🎨 JSON Canvas
Crie e edite quadros visuais com nós e conexões (arquivos `.canvas`).

**Principais recursos:**
- Nós de texto, arquivo, link e grupo
- Conexões direcionais com labels
- Cores e estilos customizados
- Layout infinito
- Validação de IDs e referências

**Quando usar:** Mapas mentais, fluxogramas, brainstorming, visualização de projetos.

---

### 5. 🌐 Defuddle
Extraia conteúdo limpo de páginas web removendo navegação e elementos desnecessários.

**Principais recursos:**
- Conversão de HTML para Markdown limpo
- Remoção automática de clutter
- Economia de tokens
- Ideal para documentação online

**Quando usar:** Salvar artigos, documentação web, pesquisa online.

## 🚀 Instalação

### Opção 1: Instalação Manual

1. Clone este repositório:
```bash
git clone https://github.com/inz-brasil/obsidian-inz.git
```

2. Copie as pastas de skills para o diretório do Kiro:
```bash
cp -r obsidian-inz/* ~/.kiro/skills/
```

### Opção 2: Instalação via Git Submodule (Recomendado)

Se você já tem um vault Obsidian com Kiro configurado:

```bash
cd "seu-vault/.kiro/skills"
git submodule add https://github.com/inz-brasil/obsidian-inz.git
```

### Opção 3: Download Direto

1. Baixe o [ZIP do repositório](https://github.com/inz-brasil/obsidian-inz/archive/refs/heads/main.zip)
2. Extraia para `~/.kiro/skills/` ou `.kiro/skills/` no seu vault

## 💡 Como Usar

### Ativando uma Skill

No Kiro AI, use o comando `discloseContext` com o nome da skill:

```
Ative a skill obsidian-markdown
```

Ou simplesmente mencione o contexto relevante:

```
Crie uma nota em Markdown com wikilinks e callouts
```

O Kiro detectará automaticamente que precisa da skill `obsidian-markdown`.

### Desativando uma Skill

As skills são carregadas sob demanda e não precisam ser desativadas manualmente. O contexto é gerenciado automaticamente pelo Kiro.

## 📚 Documentação Detalhada

Cada skill possui documentação completa no arquivo `SKILL.md`:

- **[obsidian-cli/SKILL.md](obsidian-cli/SKILL.md)** - Referência completa de comandos CLI
- **[obsidian-markdown/SKILL.md](obsidian-markdown/SKILL.md)** - Sintaxe Markdown do Obsidian
- **[obsidian-bases/SKILL.md](obsidian-bases/SKILL.md)** - Schema e exemplos de Bases
- **[json-canvas/SKILL.md](json-canvas/SKILL.md)** - Especificação JSON Canvas
- **[defuddle/SKILL.md](defuddle/SKILL.md)** - Uso do Defuddle CLI

### Arquivos de Referência

Algumas skills incluem documentação adicional na pasta `references/`:

```
obsidian-bases/references/
├── FUNCTIONS_REFERENCE.md    # Todas as funções disponíveis
└── EXAMPLES.md                # Exemplos completos de bases

json-canvas/references/
└── EXAMPLES.md                # Exemplos de canvas (mapas mentais, fluxogramas)

obsidian-markdown/references/
├── CALLOUTS.md                # Tipos de callouts e customização
├── EMBEDS.md                  # Tipos de embeds suportados
└── PROPERTIES.md              # Propriedades e frontmatter
```

## 🎓 Exemplos de Uso

### Exemplo 1: Criar uma Nota com Markdown

```markdown
Prompt: "Crie uma nota sobre Python com wikilinks para conceitos relacionados"

Resultado:
---
title: Python Básico
tags:
  - programação
  - python
---

# Python Básico

Python é uma linguagem de programação interpretada. Veja [[Linguagens Interpretadas]] para mais detalhes.

> [!tip] Dica
> Use [[Virtual Environments]] para isolar dependências.

## Conceitos Importantes

- [[Tipos de Dados]]
- [[Estruturas de Controle]]
- [[Funções em Python]]
```

### Exemplo 2: Criar uma Base de Tarefas

```yaml
Prompt: "Crie uma base para rastrear minhas tarefas com prioridade e prazo"

Resultado: tasks.base
---
filters:
  and:
    - file.hasTag("tarefa")
    - 'status != "concluído"'

formulas:
  dias_restantes: 'if(prazo, (date(prazo) - today()).days, "")'
  urgente: 'if(dias_restantes && dias_restantes < 3, "🔥", "")'

views:
  - type: table
    name: "Tarefas Ativas"
    order:
      - file.name
      - prioridade
      - prazo
      - formula.dias_restantes
      - formula.urgente
    groupBy:
      property: prioridade
      direction: DESC
```

### Exemplo 3: Criar um Canvas de Projeto

```json
Prompt: "Crie um canvas mostrando as fases do meu projeto"

Resultado: projeto.canvas
{
  "nodes": [
    {
      "id": "a1b2c3d4e5f67890",
      "type": "text",
      "x": 0,
      "y": 0,
      "width": 300,
      "height": 150,
      "text": "# Planejamento\n\n- Definir escopo\n- Estimar tempo",
      "color": "3"
    },
    {
      "id": "b2c3d4e5f6789012",
      "type": "text",
      "x": 400,
      "y": 0,
      "width": 300,
      "height": 150,
      "text": "# Desenvolvimento\n\n- Implementar features\n- Testes",
      "color": "4"
    }
  ],
  "edges": [
    {
      "id": "edge001",
      "fromNode": "a1b2c3d4e5f67890",
      "toNode": "b2c3d4e5f6789012",
      "label": "próxima fase"
    }
  ]
}
```

### Exemplo 4: Usar CLI para Automação

```bash
# Criar nota diária e adicionar tarefa
obsidian daily:create
obsidian daily:append content="- [ ] Revisar código do projeto X"

# Buscar todas as notas sobre Python
obsidian search query="python" limit=10

# Definir propriedade em uma nota
obsidian property:set name="status" value="em-progresso" file="Projeto Alpha"
```

## 🛠️ Estrutura de uma Skill

Cada skill segue esta estrutura:

```
skill-name/
├── SKILL.md              # Documentação principal (obrigatório)
├── references/           # Documentação adicional (opcional)
│   ├── EXAMPLES.md
│   └── REFERENCE.md
└── assets/               # Imagens e recursos (opcional)
```

### Frontmatter do SKILL.md

```yaml
---
name: skill-name
description: Breve descrição do que a skill faz e quando usar
---
```

## 🤝 Contribuindo

Contribuições são bem-vindas! Veja como você pode ajudar:

### Reportar Bugs

Abra uma [issue](https://github.com/inz-brasil/obsidian-inz/issues) descrevendo:
- O que você esperava que acontecesse
- O que realmente aconteceu
- Passos para reproduzir
- Versão do Obsidian e Kiro

### Sugerir Melhorias

- Novas skills
- Melhorias na documentação
- Exemplos adicionais
- Correções de erros

### Enviar Pull Requests

1. Fork o repositório
2. Crie uma branch: `git checkout -b minha-feature`
3. Commit suas mudanças: `git commit -m 'Adiciona nova feature'`
4. Push para a branch: `git push origin minha-feature`
5. Abra um Pull Request

### Diretrizes

- Mantenha a documentação em português
- Siga a estrutura existente de skills
- Inclua exemplos práticos
- Teste suas mudanças antes de enviar
- Documente breaking changes

## 📖 Recursos Adicionais

### Documentação Oficial

- [Obsidian Help](https://help.obsidian.md/)
- [Obsidian CLI Docs](https://help.obsidian.md/cli)
- [JSON Canvas Spec](https://jsoncanvas.org/)
- [Kiro AI Documentation](https://docs.kiro.ai/)

### Comunidade

- [Obsidian Forum](https://forum.obsidian.md/)
- [Obsidian Discord](https://discord.gg/obsidianmd)
- [INZ Brasil GitHub](https://github.com/inz-brasil)

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🙏 Agradecimentos

- Equipe do [Obsidian](https://obsidian.md/) pelo excelente aplicativo
- Equipe do [Kiro AI](https://kiro.ai/) pela plataforma de IA
- Comunidade Obsidian pelas contribuições e feedback
- [INZ Brasil](https://github.com/inz-brasil) por manter este repositório

---

**Desenvolvido com ❤️ pela comunidade INZ Brasil**

Para dúvidas ou suporte, abra uma [issue](https://github.com/inz-brasil/obsidian-inz/issues) ou entre em contato através do nosso [GitHub](https://github.com/inz-brasil).
