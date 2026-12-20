# Política de segurança

## Versões com suporte

Só a versão mais recente (branch `main`, publicada em <https://waitorbuy.guaxim.com>) recebe correções de segurança.

## Como reportar uma vulnerabilidade

**Não abra uma issue pública** e não divulgue a falha antes da correção.

1. Abra um relatório privado: aba **Security** do repositório, **Report a vulnerability** (aviso de segurança privado do GitHub).
2. Descreva o problema, os passos para reproduzir e o impacto. Não inclua dados de usuários reais.
3. Aguarde o retorno dos mantenedores. A meta é responder em até 5 dias úteis e corrigir as falhas confirmadas o quanto antes.

Teste apenas contas e dados seus. Não faça ataques de negação de serviço, varredura em massa nem acesso a dados de terceiros.

## O que não deve estar no repositório

Chaves, tokens, `.env` e `firebase/credentials.json` ficam fora do git. Se você encontrar algum segredo versionado, reporte pelo mesmo canal privado.
