# Contribuindo para Olive Health

Obrigado por considerar contribuir para os projetos da Olive Health! 🎉

## 📋 Índice

- [Código de Conduta](#código-de-conduta)
- [Como Posso Contribuir?](#como-posso-contribuir)
- [Guia de Estilo](#guia-de-estilo)
- [Processo de Desenvolvimento](#processo-de-desenvolvimento)
- [Processo de Pull Request](#processo-de-pull-request)

## 📜 Código de Conduta

Este projeto e todos os participantes estão sujeitos ao [Código de Conduta](CODE_OF_CONDUCT.md). Ao participar, espera-se que você mantenha este código. Por favor, reporte comportamentos inaceitáveis.

## 🤝 Como Posso Contribuir?

### Reportando Bugs

Antes de criar um bug report, por favor:

1. **Verifique a documentação** - o problema pode já estar documentado
2. **Pesquise issues existentes** - alguém pode já ter reportado o problema
3. **Use o template de bug report** - isso ajuda a coletar todas as informações necessárias

### Sugerindo Melhorias

Para sugerir melhorias:

1. **Use o template de feature request**
2. **Explique claramente o benefício** da funcionalidade
3. **Forneça exemplos e casos de uso**

### Contribuindo com Código

1. **Fork o repositório**
2. **Crie uma branch** a partir de `main`: `git checkout -b feature/sua-feature`
3. **Faça suas alterações**
4. **Escreva ou atualize testes**
5. **Garanta que todos os testes passem**
6. **Commit suas mudanças** seguindo os padrões de commit
7. **Push para sua branch**: `git push origin feature/sua-feature`
8. **Abra um Pull Request**

## 🎨 Guia de Estilo

### Mensagens de Commit

Seguimos o [Conventional Commits](https://www.conventionalcommits.org/):

```
<tipo>(<escopo>): <assunto>

<corpo>

<rodapé>
```

**Tipos:**
- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `docs`: Mudanças na documentação
- `style`: Formatação, ponto e vírgula faltando, etc
- `refactor`: Refatoração de código
- `test`: Adicionando testes
- `chore`: Manutenção de código

**Exemplos:**
```
feat(auth): adiciona autenticação OAuth2
fix(api): corrige erro 500 no endpoint /users
docs(readme): atualiza instruções de instalação
```

### Estilo de Código

- **JavaScript/TypeScript**: Seguimos o [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- **Python**: Seguimos o [PEP 8](https://www.python.org/dev/peps/pep-0008/)
- **Java**: Seguimos o [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)

Use os linters configurados no projeto:
```bash
# JavaScript/TypeScript
npm run lint

# Python
pylint src/

# Java
mvn checkstyle:check
```

### Documentação de Código

- **Comente código complexo** e decisões não-óbvias
- **Use JSDoc/Javadoc/Docstrings** para documentar funções públicas
- **Mantenha comentários atualizados** quando alterar código

## 🔄 Processo de Desenvolvimento

### Configuração do Ambiente

1. Clone o repositório:
```bash
git clone https://github.com/olive-health/<repo-name>.git
cd <repo-name>
```

2. Instale as dependências:
```bash
# Node.js
npm install

# Python
pip install -r requirements.txt

# Java
mvn install
```

3. Configure as variáveis de ambiente:
```bash
cp .env.example .env
# Edite .env com suas configurações
```

### Executando Testes

```bash
# Todos os testes
npm test

# Testes unitários
npm run test:unit

# Testes de integração
npm run test:integration

# Com cobertura
npm run test:coverage
```

### Executando o Projeto Localmente

```bash
# Modo de desenvolvimento
npm run dev

# Modo de produção
npm run build
npm start
```

## 🔀 Processo de Pull Request

### Antes de Submeter

- [ ] Código segue os guias de estilo do projeto
- [ ] Código foi revisado por você mesmo
- [ ] Comentários foram adicionados em código complexo
- [ ] Documentação foi atualizada
- [ ] Não há novos warnings
- [ ] Testes foram adicionados/atualizados
- [ ] Todos os testes passam
- [ ] Issue relacionada foi linkada no PR

### Durante a Revisão

- **Seja receptivo ao feedback** - revisões existem para melhorar o código
- **Responda aos comentários** - explique suas decisões quando necessário
- **Faça as alterações solicitadas** - atualize o PR com as correções
- **Resolva conversas** - marque como resolvido após implementar mudanças

### Após a Aprovação

- **Não faça force push** após aprovação, a menos que solicitado
- **Aguarde o merge** - maintainers farão o merge quando apropriado
- **Delete sua branch** após o merge

## 📞 Precisa de Ajuda?

- 💬 Abra uma [Discussion](https://github.com/orgs/olive-health/discussions)
- 📧 Entre em contato com o time
- 📚 Consulte a [documentação](https://github.com/olive-health)

## 📝 Licença

Ao contribuir, você concorda que suas contribuições serão licenciadas sob a mesma licença do projeto.

---

Obrigado por contribuir! 🚀
