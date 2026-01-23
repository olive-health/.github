# .github

Este é o repositório oficial da Oliv-e Health com configurações gerais do GitHub.

## Sobre este repositório

Este repositório é especial: ele hospeda arquivos de saúde da comunidade (Community Health Files) que servem como padrão para **toda a organização**. Se um repositório individual da organização não tiver esses arquivos configurados, o GitHub usará as versões definidas aqui.

## Conteúdo

### 📝 Templates
- **Pull Request Template** (`.github/pull_request_template.md`): Define o esqueleto padrão para a descrição de novos Pull Requests, garantindo que informações como "Tipo da Mudança" e "Evidências" sejam sempre preenchidas.

### 🛡️ Governança e Segurança
- **CODEOWNERS** (`.github/CODEOWNERS`): Define automaticamente quem são os responsáveis pelo código (reviewers) quando um PR é aberto. Isso garante que as pessoas certas sejam notificadas.
- **Dependabot** (`.github/dependabot.yml`): Configura o robô do GitHub para verificar atualizações de segurança e versões de dependências automaticamente.

## Como usar
Qualquer alteração feita nestes arquivos afetará o padrão sugerido para todos os novos PRs e issues e configurações da organização Oliv-e Health.

Para propor uma mudança nos padrões globais, abra um PR neste repositório.
