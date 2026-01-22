# Olive Health - Organization Standards

<div align="center">

![Olive Health Logo](https://via.placeholder.com/200x100?text=Olive+Health)

**Arquivos de saúde da comunidade padrão para toda a organização Olive Health**

[![GitHub](https://img.shields.io/badge/GitHub-olive--health-blue?logo=github)](https://github.com/olive-health)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

</div>

---

## 📖 Sobre este Repositório

Este é o repositório `.github` da organização **Olive Health**, que contém arquivos de saúde da comunidade padrão que se aplicam a todos os repositórios da organização que não possuem seus próprios arquivos.

## 📋 Conteúdo

### 📝 Templates

#### Pull Request Template
- **Localização**: `.github/PULL_REQUEST_TEMPLATE.md`
- **Características**:
  - ✅ Descrição detalhada das mudanças
  - 🔗 Link para issue do Jira
  - 🎯 Tipo de mudança (bug fix, feature, etc)
  - ✅ Checklist de qualidade
  - 📸 Seção de evidências (antes/depois)
  - 🔄 Análise de impacto
  - 👥 Sugestão de revisores

#### Issue Templates
- **Bug Report** (`.github/ISSUE_TEMPLATE/bug_report.md`)
  - Descrição detalhada do problema
  - Passos para reproduzir
  - Ambiente de teste
  - Análise de impacto
  
- **Feature Request** (`.github/ISSUE_TEMPLATE/feature_request.md`)
  - Descrição da funcionalidade
  - Problema que resolve
  - Critérios de aceitação
  - Análise de prioridade

### 📚 Documentação Padrão

#### [CONTRIBUTING.md](.github/CONTRIBUTING.md)
Guia completo de contribuição incluindo:
- 🤝 Como contribuir
- 🎨 Guias de estilo de código
- 📝 Padrões de commit (Conventional Commits)
- 🔄 Processo de desenvolvimento
- 🔀 Processo de Pull Request
- 🧪 Como executar testes

#### [CODE_OF_CONDUCT.md](.github/CODE_OF_CONDUCT.md)
Código de conduta baseado no Contributor Covenant:
- ✅ Padrões de comportamento
- ❌ Comportamentos inaceitáveis
- 🛡️ Responsabilidades dos mantenedores
- 📞 Como reportar violações

#### [SECURITY.md](.github/SECURITY.md)
Política de segurança abrangente:
- 🔒 Versões suportadas
- 🚨 Como reportar vulnerabilidades
- 🔄 Processo de resposta
- 🛡️ Práticas de segurança recomendadas
- 🏆 Programa de reconhecimento

#### [SUPPORT.md](.github/SUPPORT.md)
Recursos de suporte:
- 💡 Como obter ajuda
- 📚 Links para documentação
- 💬 Canais de comunicação
- 🐛 Como reportar bugs
- ❓ FAQ

### 🔄 Workflow Templates

Templates de CI/CD prontos para usar:

#### Node.js CI (`workflow-templates/node-ci.yml`)
```yaml
- Lint com ESLint
- Testes em múltiplas versões do Node
- Build e artifacts
- Coverage com Codecov
```

#### Python CI (`workflow-templates/python-ci.yml`)
```yaml
- Lint com flake8, black, isort
- Testes em múltiplas versões do Python
- Security scan com safety e bandit
- Coverage com pytest-cov
```

#### CodeQL Security (`workflow-templates/codeql-analysis.yml`)
```yaml
- Análise de segurança automática
- Suporte para múltiplas linguagens
- Scan agendado semanal
```

## 🚀 Como Usar

### Para Novos Repositórios

Os templates e políticas neste repositório serão automaticamente aplicados a todos os novos repositórios da organização que não possuírem seus próprios arquivos.

### Para Repositórios Existentes

Para adotar estes padrões em um repositório existente:

1. **Templates de Issues e PRs**: Copie os templates para `.github/` no seu repositório
2. **Workflows**: Use os templates através da interface do GitHub Actions
3. **Documentação**: Referencie ou copie os documentos conforme necessário

### Aplicando Workflows

1. Vá para o seu repositório
2. Clique em "Actions"
3. Clique em "New workflow"
4. Escolha um dos templates da organização
5. Personalize conforme necessário

## 🎯 Melhores Práticas

### Para Pull Requests

- ✅ Preencha **todos** os campos do template
- 🔗 **Sempre** inclua o link do Jira
- 📸 Adicione **evidências visuais** para mudanças de UI
- ✅ Complete o **checklist** antes de solicitar revisão
- 🔄 Verifique o **impacto** das suas mudanças

### Para Commits

Use o formato Conventional Commits:

```bash
feat(auth): adiciona login com OAuth2
fix(api): corrige erro 500 em /users
docs(readme): atualiza instruções de setup
```

### Para Issues

- 🔍 **Pesquise** antes de abrir nova issue
- 📝 Use o **template apropriado**
- 🔗 Inclua **link do Jira** quando disponível
- 📸 Adicione **screenshots** quando relevante
- 🎯 Seja **específico** e **claro**

## 🔧 Personalização

Se um repositório precisa de templates ou políticas diferentes:

1. Crie os arquivos correspondentes no próprio repositório
2. Os arquivos locais terão prioridade sobre os da organização
3. Mantenha a consistência com os padrões organizacionais quando possível

## 📊 Estrutura de Arquivos

```
.github/
├── ISSUE_TEMPLATE/
│   ├── bug_report.md          # Template para reportar bugs
│   ├── feature_request.md     # Template para solicitar features
│   └── config.yml             # Configuração dos templates
├── PULL_REQUEST_TEMPLATE.md   # Template para PRs
├── CONTRIBUTING.md            # Guia de contribuição
├── CODE_OF_CONDUCT.md         # Código de conduta
├── SECURITY.md                # Política de segurança
├── SUPPORT.md                 # Recursos de suporte
└── workflow-templates/        # Templates de workflows
    ├── node-ci.yml            # CI para Node.js
    ├── python-ci.yml          # CI para Python
    └── codeql-analysis.yml    # Análise de segurança
```

## 🤝 Contribuindo

Quer melhorar nossos padrões? Veja [CONTRIBUTING.md](.github/CONTRIBUTING.md) para detalhes.

### Sugestões de Melhorias

Para sugerir melhorias nestes padrões:

1. Abra uma issue descrevendo a melhoria
2. Justifique como isso beneficia a organização
3. Aguarde discussão e aprovação da equipe
4. Implemente as mudanças aprovadas

## 📞 Contato

- 💬 [GitHub Discussions](https://github.com/orgs/olive-health/discussions)
- 📧 Email: dev@olive-health.com
- 📚 [Documentação](https://github.com/olive-health)

## 📜 Licença

Este repositório e seus templates são disponibilizados para uso interno da organização Olive Health.

---

<div align="center">

**Feito com ❤️ pela equipe Olive Health**

[GitHub](https://github.com/olive-health) • [Website](https://olive-health.com)

</div>