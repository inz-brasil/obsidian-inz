# 🤝 Guia de Contribuição

Obrigado por considerar contribuir com o projeto Obsidian Skills para Kiro AI! Este documento fornece diretrizes para contribuir com o projeto.

## 📋 Índice

- [Código de Conduta](#código-de-conduta)
- [Como Posso Contribuir?](#como-posso-contribuir)
- [Diretrizes de Desenvolvimento](#diretrizes-de-desenvolvimento)
- [Processo de Pull Request](#processo-de-pull-request)
- [Padrões de Commit](#padrões-de-commit)
- [Estrutura de uma Skill](#estrutura-de-uma-skill)

## 📜 Código de Conduta

Este projeto segue um código de conduta para garantir um ambiente acolhedor e inclusivo:

- Use linguagem acolhedora e inclusiva
- Respeite pontos de vista e experiências diferentes
- Aceite críticas construtivas com elegância
- Foque no que é melhor para a comunidade
- Mostre empatia com outros membros da comunidade

## 🎯 Como Posso Contribuir?

### Reportar Bugs

Antes de criar um relatório de bug, verifique se o problema já não foi reportado. Se você encontrar um bug:

1. Abra uma [issue](https://github.com/inz-brasil/obsidian-inz/issues/new)
2. Use um título claro e descritivo
3. Descreva os passos exatos para reproduzir o problema
4. Forneça exemplos específicos
5. Descreva o comportamento observado e o esperado
6. Inclua informações sobre seu ambiente:
   - Versão do Obsidian
   - Versão do Kiro AI
   - Sistema operacional

### Sugerir Melhorias

Se você tem uma ideia para melhorar o projeto:

1. Verifique se a sugestão já não existe nas issues
2. Abra uma nova issue com o prefixo `[FEATURE]`
3. Descreva claramente a melhoria proposta
4. Explique por que essa melhoria seria útil
5. Forneça exemplos de uso, se possível

### Contribuir com Código

1. Fork o repositório
2. Crie uma branch a partir de `main`
3. Faça suas alterações
4. Teste suas alterações
5. Commit seguindo os [padrões de commit](#padrões-de-commit)
6. Push para sua branch
7. Abra um Pull Request

## 🛠️ Diretrizes de Desenvolvimento

### Estrutura de Diretórios

```
skill-name/
├── SKILL.md              # Documentação principal (obrigatório)
├── references/           # Documentação adicional (opcional)
│   ├── EXAMPLES.md      # Exemplos práticos
│   ├── REFERENCE.md     # Referência técnica detalhada
│   └── FUNCTIONS.md     # Referência de funções (se aplicável)
└── assets/              # Imagens e recursos (opcional)
    └── images/
```

### Padrões de Documentação

#### Frontmatter do SKILL.md

Todo arquivo `SKILL.md` deve começar com frontmatter YAML:

```yaml
---
name: skill-name
description: Descrição concisa do que a skill faz e quando usar (máximo 2 linhas)
---
```

#### Estrutura do SKILL.md

```markdown
---
name: skill-name
description: Breve descrição
---

# Nome da Skill

Parágrafo introdutório explicando o propósito da skill.

## Workflow

Seção descrevendo o fluxo de trabalho típico (se aplicável).

## Sintaxe / Schema / Comandos

Documentação técnica principal com exemplos.

## Exemplos Completos

Exemplos práticos e casos de uso reais.

## Referências

Links para documentação oficial e recursos adicionais.
```

### Padrões de Código

#### Exemplos de Código

- Use blocos de código com syntax highlighting apropriado
- Inclua comentários explicativos quando necessário
- Forneça exemplos completos e funcionais
- Mostre tanto casos simples quanto avançados

#### Markdown

- Use títulos hierárquicos corretamente (H1 → H2 → H3)
- Inclua tabelas para referências rápidas
- Use listas para enumerar itens
- Adicione emojis para melhorar a legibilidade (com moderação)
- Mantenha linhas com no máximo 120 caracteres quando possível

#### YAML/JSON

- Use indentação de 2 espaços
- Valide a sintaxe antes de commitar
- Inclua comentários explicativos
- Forneça valores de exemplo realistas

### Testes

Antes de submeter um PR:

1. **Teste a sintaxe**: Valide YAML/JSON/Markdown
2. **Teste no Kiro**: Ative a skill e teste os exemplos
3. **Teste no Obsidian**: Verifique se os exemplos funcionam
4. **Revise links**: Certifique-se de que todos os links funcionam
5. **Revise ortografia**: Corrija erros de português

## 🔄 Processo de Pull Request

### Antes de Submeter

- [ ] Testei minhas alterações localmente
- [ ] Atualizei a documentação relevante
- [ ] Adicionei exemplos quando apropriado
- [ ] Segui os padrões de código do projeto
- [ ] Meu código não gera novos warnings
- [ ] Verifiquei que não há conflitos com a branch main

### Criando o PR

1. Use um título claro e descritivo
2. Descreva as mudanças em detalhes
3. Referencie issues relacionadas (ex: `Closes #123`)
4. Adicione screenshots se relevante
5. Marque como draft se ainda estiver em progresso

### Template de PR

```markdown
## Descrição

Breve descrição das mudanças.

## Tipo de Mudança

- [ ] Bug fix
- [ ] Nova feature
- [ ] Breaking change
- [ ] Documentação

## Checklist

- [ ] Testei localmente
- [ ] Atualizei documentação
- [ ] Adicionei exemplos
- [ ] Segui padrões de código

## Issues Relacionadas

Closes #123
```

### Revisão

- Responda aos comentários de forma construtiva
- Faça as alterações solicitadas
- Marque conversas como resolvidas quando apropriado
- Seja paciente - revisões podem levar alguns dias

## 📝 Padrões de Commit

Usamos [Conventional Commits](https://www.conventionalcommits.org/) para mensagens de commit:

### Formato

```
<tipo>(<escopo>): <descrição>

[corpo opcional]

[rodapé opcional]
```

### Tipos

- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `docs`: Mudanças na documentação
- `style`: Formatação, ponto e vírgula, etc
- `refactor`: Refatoração de código
- `test`: Adição ou correção de testes
- `chore`: Tarefas de manutenção

### Exemplos

```bash
feat(obsidian-cli): adiciona comando para buscar tags

fix(obsidian-bases): corrige validação de fórmulas com datas

docs(readme): atualiza seção de instalação

style(json-canvas): formata exemplos de código

refactor(obsidian-markdown): simplifica lógica de wikilinks

chore: atualiza .gitignore
```

### Mensagens em Português

- Use português para mensagens de commit
- Seja claro e conciso
- Use imperativo ("adiciona" não "adicionado")
- Primeira linha com no máximo 72 caracteres

## 🎨 Estrutura de uma Skill

### Criando uma Nova Skill

1. **Crie o diretório**:
```bash
mkdir skill-name
cd skill-name
```

2. **Crie o SKILL.md**:
```markdown
---
name: skill-name
description: O que a skill faz e quando usar
---

# Skill Name

[Conteúdo da documentação]
```

3. **Adicione referências** (opcional):
```bash
mkdir references
touch references/EXAMPLES.md
touch references/REFERENCE.md
```

4. **Teste a skill**:
- Ative no Kiro AI
- Teste todos os exemplos
- Valide a sintaxe

5. **Documente**:
- Adicione ao README principal
- Inclua exemplos práticos
- Liste casos de uso

### Atualizando uma Skill Existente

1. Leia a documentação atual completamente
2. Identifique o que precisa ser mudado
3. Mantenha a consistência com o estilo existente
4. Atualize exemplos se necessário
5. Teste as mudanças
6. Documente breaking changes

## 🐛 Reportando Problemas

### Informações Úteis

Ao reportar um problema, inclua:

- **Versão do Obsidian**: Help → About
- **Versão do Kiro**: Sobre o Kiro
- **Sistema Operacional**: Windows/macOS/Linux + versão
- **Skill afetada**: Nome da skill
- **Comportamento esperado**: O que deveria acontecer
- **Comportamento atual**: O que está acontecendo
- **Passos para reproduzir**: Como replicar o problema
- **Logs/Screenshots**: Se aplicável

### Template de Issue

```markdown
## Descrição do Problema

Breve descrição do que está errado.

## Ambiente

- Obsidian: v1.x.x
- Kiro: v1.x.x
- OS: Windows 11 / macOS 14 / Ubuntu 22.04
- Skill: obsidian-markdown

## Passos para Reproduzir

1. Ative a skill X
2. Execute o comando Y
3. Observe o erro Z

## Comportamento Esperado

O que deveria acontecer.

## Comportamento Atual

O que está acontecendo.

## Screenshots/Logs

[Se aplicável]
```

## 💬 Comunicação

### Onde Pedir Ajuda

- **Issues**: Para bugs e features
- **Discussions**: Para perguntas e ideias
- **Discord**: Para chat em tempo real (se disponível)

### Boas Práticas

- Seja respeitoso e profissional
- Forneça contexto suficiente
- Use formatação Markdown
- Seja paciente aguardando respostas
- Agradeça pela ajuda recebida

## 🎓 Recursos para Contribuidores

### Documentação Oficial

- [Obsidian API](https://docs.obsidian.md/)
- [Kiro AI Docs](https://docs.kiro.ai/)
- [Markdown Guide](https://www.markdownguide.org/)
- [YAML Spec](https://yaml.org/spec/)
- [JSON Canvas Spec](https://jsoncanvas.org/)

### Ferramentas Úteis

- [Markdown Linter](https://github.com/DavidAnson/markdownlint)
- [YAML Validator](https://www.yamllint.com/)
- [JSON Validator](https://jsonlint.com/)
- [Conventional Commits](https://www.conventionalcommits.org/)

## 📄 Licença

Ao contribuir, você concorda que suas contribuições serão licenciadas sob a Licença MIT.

---

**Obrigado por contribuir! 🎉**

Se tiver dúvidas, abra uma issue ou entre em contato através do GitHub.
