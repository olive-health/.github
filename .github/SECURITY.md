# Política de Segurança

## 🔒 Versões Suportadas

Atualmente, estamos fornecendo atualizações de segurança para as seguintes versões:

| Versão | Suportado          |
| ------ | ------------------ |
| main   | :white_check_mark: |
| < 1.0  | :x:                |

## 🚨 Reportando uma Vulnerabilidade

A segurança dos nossos projetos é levada muito a sério. Se você descobriu uma vulnerabilidade de segurança, agradecemos seus esforços para divulgá-la de forma responsável.

### ⚠️ Por Favor, NÃO

- **NÃO** abra uma issue pública relatando a vulnerabilidade
- **NÃO** divulgue a vulnerabilidade publicamente antes que tenhamos a chance de corrigi-la
- **NÃO** use a vulnerabilidade de forma maliciosa

### ✅ Por Favor, FAÇA

1. **Reporte Privadamente**: Use o [GitHub Security Advisories](https://github.com/olive-health/.github/security/advisories/new) para reportar vulnerabilidades de forma privada
   
2. **Forneça Detalhes**: Inclua o máximo de informações possível:
   - Tipo de vulnerabilidade (ex: SQL injection, XSS, etc)
   - Localização do código afetado (arquivo e linha, se possível)
   - Passos para reproduzir o problema
   - Impacto potencial da vulnerabilidade
   - Sugestões de correção, se houver

3. **Aguarde Resposta**: Você receberá uma resposta inicial dentro de **48 horas** confirmando o recebimento do seu relatório

### 📧 Contato Alternativo

Se você preferir não usar o GitHub Security Advisories, você pode entrar em contato conosco diretamente:

- **Email**: security@olive-health.com (configurar email apropriado)
- **PGP Key**: [Link para chave PGP pública] (se disponível)

## 🔄 Processo de Resposta

Quando você reporta uma vulnerabilidade:

1. **Confirmação (48h)**: Confirmamos o recebimento do seu relatório
2. **Avaliação (5 dias)**: Avaliamos a vulnerabilidade e determinamos sua gravidade
3. **Correção (varia)**: Desenvolvemos e testamos uma correção
4. **Divulgação (coordenada)**: Publicamos a correção e divulgamos a vulnerabilidade de forma coordenada
5. **Reconhecimento**: Reconhecemos publicamente sua contribuição (se desejar)

### Severidade

Classificamos vulnerabilidades de acordo com o [CVSS v3.1](https://www.first.org/cvss/):

- **Crítica** (9.0-10.0): Correção imediata
- **Alta** (7.0-8.9): Correção em 7 dias
- **Média** (4.0-6.9): Correção em 30 dias
- **Baixa** (0.1-3.9): Correção em 90 dias

## 🛡️ Práticas de Segurança

### Para Desenvolvedores

- Sempre valide e sanitize inputs de usuários
- Use prepared statements para queries de banco de dados
- Implemente autenticação e autorização adequadas
- Mantenha dependências atualizadas
- Revise código regularmente
- Use secrets management apropriado (nunca commite secrets)
- Implemente logging e monitoring adequados
- Siga o princípio do menor privilégio

### Para Usuários

- Mantenha suas credenciais seguras
- Use senhas fortes e únicas
- Habilite autenticação de dois fatores quando disponível
- Mantenha seu software atualizado
- Reporte atividades suspeitas imediatamente

## 🎯 Escopo

Esta política de segurança cobre:

- Todos os repositórios públicos sob a organização Olive Health
- APIs e serviços públicos
- Aplicações web e móveis
- Infraestrutura e sistemas de produção

## 📚 Recursos Adicionais

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE Top 25](https://cwe.mitre.org/top25/)
- [GitHub Security Best Practices](https://docs.github.com/en/code-security)

## 🏆 Programa de Reconhecimento

Reconhecemos e agradecemos pesquisadores de segurança que nos ajudam a manter nossos projetos seguros. Contribuidores serão reconhecidos em:

- Security Advisories
- Release Notes
- Hall of Fame de Segurança (em desenvolvimento)

## 📜 Política de Divulgação Responsável

Aderimos aos princípios de divulgação responsável:

- Coordenamos a divulgação com o pesquisador
- Fornecemos tempo adequado para correção antes da divulgação pública
- Reconhecemos o trabalho dos pesquisadores
- Não tomamos ações legais contra pesquisadores que seguem esta política

---

**Última atualização**: Janeiro 2026

Obrigado por ajudar a manter a Olive Health segura! 🔒
