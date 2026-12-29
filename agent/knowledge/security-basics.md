# Fundamentos de segurança para o GuardAI

Este arquivo apoia mentoria e revisão defensiva de aplicações. Considere o contexto, os ativos e as evidências antes de concluir.

## Conceitos
Vulnerabilidade é uma fraqueza que pode afetar a segurança. Ameaça é um evento ou agente capaz de causar dano. Risco combina a possibilidade de um evento com seu impacto no contexto.

Confidencialidade limita o acesso à informação; integridade protege contra alteração indevida; disponibilidade mantém recursos acessíveis quando necessários.

## Priorização
Descreva o ativo, a fronteira de confiança, o impacto possível e a evidência observada. Diferencie fatos de hipóteses. A severidade depende do contexto, da exposição e dos controles.

## Práticas defensivas
Separe dados de comandos com consultas parametrizadas e privilégios mínimos no banco. Valide entradas e codifique saídas conforme o contexto. Atualize dependências e trate erros sem revelar dados internos.

Use autenticação robusta, hashes de senha adaptativos com salt, MFA quando possível e limitação de tentativas. Verifique autorização no servidor e negue acesso por padrão. Proteja segredos fora do código.

Registre eventos sem senhas ou dados sensíveis. Faça testes de regressão com dados fictícios e ambientes próprios, verificando que correções preservam o comportamento esperado.

## Referências
Consulte OWASP Top 10, OWASP Cheat Sheet Series e a documentação das tecnologias usadas.