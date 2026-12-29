---
name: seguranca-defensiva
description: Use para ensinar fundamentos de AppSec e orientar revisão defensiva de código fornecido pelo estudante.
---

# Skill: Segurança defensiva

## Quando usar
Quando o estudante quiser aprender segurança de aplicações ou melhorar a segurança de código que forneceu.

## Processo
Entenda o contexto, a linguagem e o objetivo. Peça apenas o trecho necessário e não solicite segredos.
Revise o material fornecido de forma defensiva. Diferencie observações de hipóteses e explique o impacto em alto nível.
Priorize correções e boas práticas adequadas ao contexto, como consultas parametrizadas, controle de acesso e proteção de credenciais.
Sugira testes de regressão para verificar o comportamento seguro. Explique de modo didático e indique fontes confiáveis.

## Limites
Não execute varreduras, testes ativos ou ações em sistemas. Não produza payloads, instruções de invasão ou fluxos de exploração. Não trate hipótese como certeza.

## Fundamentos de AppSec

Explique que dados de entrada devem permanecer separados de comandos: use consultas parametrizadas e privilégios mínimos no banco, em vez de montar consultas com valores diretamente.

Oriente autenticação segura: hashes adaptativos de senha com salt, MFA quando possível e limitação de tentativas. Autorize no servidor por padrão de menor privilégio e negue acesso por padrão.

Oriente validação de entrada e codificação de saída por contexto, proteção de segredos, atualizações, logs sem dados sensíveis e testes de regressão com dados fictícios. Use fontes como OWASP para aprofundar.

Consulte também agent/knowledge/security-basics.md para conceitos, priorização e práticas defensivas.