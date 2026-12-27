# Testes Unitários, Integração e E2E

## Por que isso importa

Uma pergunta que trava muita gente que está aprendendo a testar: "esse teste eu escrevo de que jeito?". A resposta certa começa antes de escrever qualquer linha de teste — começa em decidir que pergunta você está tentando responder. "Essa regra isolada funciona?" é uma pergunta diferente de "o fluxo inteiro funciona para o usuário?", e cada uma pede um tipo de teste diferente. Escolher o tipo errado de teste para a pergunta que você quer responder é uma forma comum de gastar tempo escrevendo um teste lento e frágil para algo que um teste rápido e simples já resolveria.

---

## O que é, na prática

Cada tipo de teste responde uma pergunta diferente. Entender qual pergunta você quer responder é o primeiro passo para escolher o tipo certo de teste — antes de pensar em ferramenta ou sintaxe.

---

## Teste unitário

Pergunta:

```txt
Essa regra isolada funciona?
```

Exemplo:

```txt
calcular média
validar CPF
calcular total de pedido
verificar permissão
```

Um teste unitário não toca em banco de dados, rede ou sistema de arquivos — ele testa uma função ou regra isolada, passando entradas e checando a saída.

---

## Teste de integração

Pergunta:

```txt
Essas partes funcionam juntas?
```

Exemplo:

```txt
rota cria usuário no banco
login gera sessão
API grava lançamento financeiro
```

Um teste de integração já envolve mais de uma peça real (por exemplo, código e banco de dados de teste), por isso é mais lento que um unitário, mas verifica algo que o unitário não consegue: se as peças realmente se conectam do jeito esperado.

---

## Teste E2E

Pergunta:

```txt
O fluxo real funciona para o usuário?
```

Exemplo:

```txt
usuário cadastra, entra, cria item e vê resultado na tela
```

Um teste E2E ("end-to-end", ponta a ponta) simula o caminho completo que uma pessoa de verdade faria, geralmente controlando um navegador. É o tipo mais caro e mais lento, então vale reservar para os fluxos mais importantes do sistema (cadastro, login, pagamento), não para cada detalhe.

---

## Erros comuns de quem está aprendendo

```txt
escrever um teste E2E para verificar uma regra de cálculo simples
  que poderia (e deveria) ser um teste unitário — muito mais lento
  para um ganho de confiança que o unitário já entregava;
escrever só testes unitários de uma função que depende de banco,
  usando tanto mock que o teste para de verificar se a integração
  real funciona — nesse caso, falta um teste de integração;
não saber, ao escrever um teste, qual pergunta ele está tentando
  responder — isso costuma resultar em testes confusos, que
  verificam um pouco de tudo e nada com precisão;
testar só o caminho feliz em todos os tipos de teste, deixando os
  casos de erro (entrada inválida, permissão negada, falha externa)
  sem cobertura nenhuma.
```

---

## Checklist

- [ ] O tipo de teste escolhido combina com o risco?
- [ ] Casos felizes e casos de erro foram pensados?
- [ ] O teste é legível?
- [ ] O teste falha quando o comportamento quebra?
- [ ] O teste não é frágil demais?

---

## Para praticar

Escolha uma funcionalidade do seu projeto que ainda não tem teste nenhum. Para ela, responda as três perguntas: existe uma regra isolada que vale testar como unitário? Existe uma integração (banco, API) que vale testar junto? Existe um fluxo de usuário crítico que vale um teste E2E? Escreva pelo menos um teste do tipo que fizer mais sentido para o risco real dessa funcionalidade — não é obrigatório escrever os três tipos para tudo.

---

## Ver também / próxima aula

[testes-contrato-resiliencia.md](testes-contrato-resiliencia.md) (próxima aula) — depois de dominar os três tipos clássicos, esses testes cobrem o que acontece quando uma integração externa muda ou falha. Ver também: [piramide-de-testes.md](piramide-de-testes.md), [testabilidade.md](testabilidade.md).
