# Testes de Contrato e Resiliência

## Por que isso importa

Seu sistema provavelmente não vive sozinho. Ele chama uma API de pagamento, lê de um banco de dados, talvez fale com outro serviço da própria empresa. Todos os testes da pirâmide clássica (unitário, integração, E2E) costumam assumir que essas integrações estão funcionando direito. Mas o que acontece no dia em que a API de pagamento muda um campo do retorno sem avisar? Ou no dia em que o banco fica lento por 30 segundos? Se a primeira vez que você descobre a resposta para essas perguntas é durante um incidente real, o custo de descobrir é muito mais alto do que precisava ser.

Testes de contrato e resiliência existem para responder essas perguntas antes do incidente, em ambiente controlado.

---

## O que é, na prática

A pirâmide de testes clássica testa se o sistema funciona como esperado, no caminho normal. Testes de contrato e resiliência testam duas coisas diferentes: se as integrações continuam compatíveis quando um lado muda (contrato), e o que acontece quando uma dependência externa falha ou demora (resiliência). Isso é essencial em qualquer sistema que depende de mais de um serviço — o que, na prática, é quase todo sistema com banco de dados ou API externa.

---

## Testes de contrato

Garantem que dois serviços (ou frontend e API) continuam compatíveis sem precisar de um ambiente E2E completo rodando os dois juntos.

```txt
consumidor define o contrato esperado (schema, campos, tipos)
provedor roda esse contrato no próprio pipeline antes de publicar
quebra de contrato falha o build do provedor, antes de chegar em produção
```

Ferramentas comuns: Pact, schemas OpenAPI/JSON Schema validados em CI.

---

## Testes de resiliência (chaos engineering)

Verificam se o sistema se comporta de forma aceitável quando uma dependência falha — em vez de descobrir isso durante um incidente real.

```txt
o que acontece se o banco ficar lento?
o que acontece se uma API externa cair?
o que acontece se a fila travar?
o sistema degrada graciosamente ou quebra tudo?
```

Não precisa começar com ferramentas sofisticadas de chaos engineering em produção — começa testando timeout, retry e fallback em ambiente controlado, e evolui a partir daí.

---

## Exemplo

Ruim — o código chama uma API externa sem nenhuma proteção contra demora ou falha:

```js
async function buscarCotacaoDolar() {
  const resposta = await fetch('https://api-externa.com/cotacao');
  return resposta.json();
}
```

Se essa API externa ficar 30 segundos para responder (ou nunca responder), a função fica presa esperando, e quem chamou ela — provavelmente uma tela ou outro processo — fica preso também. Ninguém testou esse cenário porque, no ambiente de desenvolvimento, a API sempre responde rápido.

Melhor — timeout definido e um plano para quando a chamada falhar:

```js
async function buscarCotacaoDolar() {
  try {
    const resposta = await fetch('https://api-externa.com/cotacao', {
      signal: AbortSignal.timeout(3000), // não espera para sempre
    });
    return await resposta.json();
  } catch (erro) {
    return { cotacao: ULTIMA_COTACAO_CONHECIDA, aviso: 'usando valor em cache' };
  }
}
```

A diferença não é só "ter um try/catch" — é ter decidido, antes de a API externa falhar de verdade, o que o sistema deve fazer nesse caso.

---

## Erros comuns de quem está aprendendo

```txt
nunca ter testado o que acontece quando uma API externa demora ou
  cai — só testar o caminho onde tudo responde rápido e certo;
não definir timeout em nenhuma chamada externa, confiando que ela
  "sempre vai responder rápido" porque respondeu rápido até agora;
tratar qualquer falha de dependência externa devolvendo um erro
  genérico para o usuário, sem nenhum fallback ou retry para falhas
  que são, na maioria das vezes, temporárias;
mudar o formato de uma resposta de API (remover um campo, mudar um
  tipo) sem checar quem consome essa API — e só descobrir o
  problema quando o outro time reportar.
```

---

## Checklist

- [ ] Mudança de contrato entre serviços/API é detectada antes de produção?
- [ ] Toda chamada externa tem timeout definido?
- [ ] Existe retry com backoff para falhas transitórias?
- [ ] Existe fallback definido para quando uma dependência externa cai?
- [ ] Já foi testado o que acontece se uma dependência crítica ficar indisponível?

---

## Para praticar

Escolha uma chamada a uma API externa ou ao banco de dados no seu projeto. Verifique: ela tem timeout definido? O que o código faz se essa chamada falhar — existe tratamento, ou o erro só "sobe" sem controle? Se não houver timeout ou tratamento de falha, adicione um, e force um erro propositalmente (desligando a conexão, ou apontando para uma URL errada) para confirmar que o comportamento é o esperado.

---

## Ver também / próxima aula

[testes-unitarios-integracao-e2e.md](testes-unitarios-integracao-e2e.md) — para entender a base sobre a qual contrato e resiliência se apoiam. Ver também: [piramide-de-testes.md](piramide-de-testes.md), [testabilidade.md](testabilidade.md).
