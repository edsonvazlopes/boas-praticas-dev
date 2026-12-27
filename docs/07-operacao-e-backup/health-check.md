# Health Check

## Por que isso importa

Imagine descobrir que o sistema está fora do ar porque um cliente te mandou mensagem reclamando — e não porque alguma ferramenta avisou antes. Sem um jeito automatizado de perguntar "você está bem?" ao sistema, o primeiro sinal de problema costuma ser o usuário reclamando, o que já é tarde demais. Health check é essa pergunta automatizada: um jeito simples de qualquer ferramenta de monitoramento checar, a cada poucos segundos, se o sistema (e suas partes essenciais) ainda está funcionando.

## O que é, na prática

Health check é um endpoint (ou mecanismo equivalente) que devolve uma resposta simples dizendo se o sistema está saudável. Ferramentas de monitoramento, load balancers e orquestradores chamam esse endpoint repetidamente; se a resposta parar de vir ou indicar problema, eles podem alertar alguém ou até reiniciar o serviço automaticamente.

---

## Exemplo

Uma chamada simples:

```txt
GET /api/health
```

Resposta esperada quando tudo está bem:

```json
{
  "status": "ok",
  "database": "ok",
  "version": "1.0.0"
}
```

Se o banco de dados estiver inacessível, por exemplo, a resposta deveria refletir isso (`"database": "erro"` e um status geral diferente de `"ok"`) — em vez de o endpoint simplesmente travar ou devolver um erro genérico sem dizer qual parte falhou.

A diferença entre ter e não ter esse endpoint é a diferença entre "alguém percebeu o banco caído porque o monitoramento avisou em 30 segundos" e "alguém percebeu porque um cliente reclamou 20 minutos depois".

---

## O que verificar

- a aplicação responde (o processo está de pé);
- o banco de dados está acessível;
- serviços essenciais (fila, cache, API externa crítica) estão disponíveis;
- a versão atual em produção está identificada na resposta;
- o tempo de resposta do próprio health check está aceitável (um health check lento já é, em si, um sinal de problema).

---

## Erros comuns de quem está aprendendo

```txt
fazer o health check responder "ok" só porque o servidor web está
  de pé, sem checar nada das dependências reais (banco, fila) —
  esconde justamente o tipo de falha que mais importa detectar;
expor informação sensível na resposta (string de conexão,
  detalhes internos de erro) — o health check é, às vezes, um
  endpoint público, e não deveria vazar dado interno;
deixar o health check fazer uma verificação pesada (uma query
  cara no banco, por exemplo) — isso pode degradar o próprio
  sistema que ele deveria monitorar;
criar o endpoint e nunca conectar a nenhuma ferramenta de
  monitoramento real — o health check existir não ajuda se
  nada está checando ele de verdade.
```

---

## Checklist

- [ ] Existe health check quando o sistema justifica?
- [ ] O health check não expõe dados sensíveis?
- [ ] Banco ou dependências críticas são verificadas?
- [ ] Monitoramento pode usar esse endpoint?
- [ ] A resposta é simples e estável?

---

## Para praticar

Se o seu projeto ainda não tem um endpoint de health check, crie um simples que responda `{ "status": "ok" }`. Depois, evolua para checar de fato uma dependência real (o banco de dados, por exemplo) e devolver `"status": "erro"` quando ela estiver inacessível. Teste isso desligando a dependência de propósito (em ambiente local) e observando a resposta mudar.

---

## Ver também / próxima aula

[logs-metricas-traces.md](logs-metricas-traces.md) (próxima aula) — health check é uma verificação pontual; logs, métricas e traces complementam mostrando o que acontece continuamente, não só num instante.
