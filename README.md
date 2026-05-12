# Workflows-Automatizados-AWS-Step-Functions

# AWS Step Functions — Minhas Anotações
 
Esse repositório é o resultado do laboratório da DIO sobre AWS Step Functions. Mais do que decorar conceitos, quis registrar o que realmente fez sentido pra mim durante a prática.
 
---
 
## O que é isso, em termos simples?
 
O Step Functions é um serviço da AWS pra **orquestrar tarefas em sequência**. Pensa num fluxograma: cada caixinha é um passo, e você define o que acontece em cada um — inclusive o que fazer se der erro.
 
Antes de conhecer ele, eu ligava serviços na mão via código. Com o Step Functions, o fluxo fica visual, rastreável e muito mais fácil de entender quando algo quebra.
 
---
 
## O que aprendi
 
State Machine é o fluxo completo, escrito em JSON (Amazon States Language). Dentro dela, cada etapa é um **State**, e os tipos mais úteis são:
 
- `Task` → executa algo, geralmente uma Lambda
- `Choice` → o "if/else" do fluxo
- `Wait` → pausa por um tempo
- `Parallel` → roda várias coisas ao mesmo tempo
- `Fail` / `Succeed` → encerra o fluxo
O que mais me surpreendeu foi o **Workflow Studio** — um editor visual que deixa você montar o fluxo arrastando blocos. Ótimo pra entender antes de escrever JSON na mão.
 
Outro ponto que não esperava: o **tratamento de erro é nativo**. Cada step aceita um bloco `Catch` que redireciona o fluxo se algo falhar, sem precisar de try/catch no código.
 
---
 
## Erros que cometi
 
```
❌ Esquecer "End": true no último estado — o fluxo trava sem saber onde terminar
❌ Não configurar timeout nas Tasks — uma Lambda presa segura o fluxo por horas
❌ Usar Standard quando Express atendia melhor (e vice-versa)
```
 
---
 
## Quando vale usar?
 
Vale quando você tem mais de duas etapas encadeadas, precisa de rastreabilidade ou quer tratar falhas entre serviços sem escrever código pra isso. Pra uma chamada simples de Lambda, é exagero.
 
---
