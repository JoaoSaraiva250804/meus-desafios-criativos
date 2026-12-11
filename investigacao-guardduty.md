# Do Alerta à Resposta: Investigação de um Achado do Amazon GuardDuty

Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

## 1. Descrição do achado

- **Tipo:** Policy:IAMUser/RootCredentialUsage
- **Recurso afetado:** Conta AWS utilizada por uma pequena empresa para administrar seus serviços em nuvem.
- **Severidade:** 8.0, alta (valor utilizado para fins de simulação).
- **Quando:** 10 de dezembro de 2026, durante o período da manhã.
- **O que o GuardDuty descreve:** utilização de credenciais associadas ao usuário root da conta AWS para realizar uma atividade administrativa.

## 2. Público-alvo e objetivo

**Quem vai ler sua resposta:** um analista de infraestrutura responsável pelo gerenciamento da conta AWS, com conhecimentos básicos de segurança em nuvem.

**O que eu preciso ao final:** identificar se a utilização das credenciais foi legítima ou representa um possível comprometimento da conta, além de definir quais medidas de segurança devem ser tomadas.

## 3. Contexto do ambiente

Contexto do ambiente, até onde consigo confirmar:

- A conta AWS é utilizada para hospedar aplicações e armazenar informações da empresa.
- O acesso administrativo é realizado por profissionais autorizados da equipe de infraestrutura.
- A conta possui usuários IAM individuais para as atividades administrativas do dia a dia.
- A autenticação multifator (MFA) está configurada para o usuário root, mas ainda não confirmei se foi utilizada durante a atividade identificada.
- O AWS CloudTrail está habilitado para registrar atividades realizadas na conta.
- Ainda não foi identificado quem realizou a atividade, qual endereço IP originou o acesso ou se houve alterações nas configurações dos serviços.

## 4. Estrutura da resposta

Organize sua investigação seguindo esta ordem:

1. **Interpretação do alerta:** explique o significado do achado e os riscos envolvidos.
2. **Hipóteses:** apresente possíveis explicações para a atividade, diferenciando ações administrativas legítimas de possíveis acessos não autorizados.
3. **Evidências:** indique quais informações devem ser verificadas para confirmar ou descartar cada hipótese, identificando os serviços e registros da AWS envolvidos.
4. **Contenção:** apresente medidas de segurança recomendadas, separando ações reversíveis das mais críticas.
5. **Conclusão:** indique o nível de risco identificado e quais informações ainda são necessárias para concluir a investigação.

## 5. Regras e limitações

- Utilize exclusivamente as informações fornecidas e conhecimentos técnicos confiáveis sobre a AWS.
- Não invente endereços IP, identificadores de conta, nomes de usuários, horários ou configurações.
- Diferencie claramente fatos confirmados de hipóteses.
- Não classifique o alerta como falso positivo sem apresentar evidências que sustentem essa conclusão.
- Indique onde encontrar as evidências necessárias, como AWS CloudTrail e registros de atividade do IAM.
- Antes de recomendar qualquer ação que possa interromper serviços ou comprometer o acesso administrativo, explique seus possíveis impactos.
- Não recomende a exclusão da conta ou de recursos como primeira medida de contenção.
- Caso não existam informações suficientes, indique exatamente o que está faltando e faça perguntas para complementar a investigação.

## 6. Validação da investigação

Ao finalizar, avalie se a análise permite tomar uma decisão segura. Caso existam informações insuficientes, apresente as perguntas necessárias antes de emitir uma conclusão definitiva.

O objetivo principal é transformar um alerta do GuardDuty em uma investigação organizada, baseada em evidências e com recomendações de segurança justificáveis.