# Padrões de Projeto

## Por que isso importa

Imagine que você precisa adicionar a quinta forma de pagamento no seu sistema, e o código já tem uma sequência de `if (formaPagamento === 'cartao')`, `else if (formaPagamento === 'boleto')`, `else if (formaPagamento === 'pix')`... A cada forma nova, a função fica mais longa, mais arriscada de editar, e mais difícil de testar isoladamente. Esse tipo de problema é tão comum que, décadas atrás, programadores começaram a documentar soluções recorrentes para ele — e batizaram de "padrões de projeto".

Padrões de projeto não são truques para parecer mais experiente. São soluções já testadas para problemas estruturais que se repetem — e saber reconhecer o problema é mais importante do que saber o nome do padrão.

---

## O que é, na prática

Um padrão de projeto é uma forma comum de organizar código para resolver um tipo específico de problema de design — como criar objetos, trocar comportamento, ou isolar uma dependência externa. Eles não são bibliotecas que você instala; são formas de estruturar código que você aplica com suas próprias palavras, no seu próprio projeto.

O erro mais comum é usar um padrão para "parecer profissional", sem que ele resolva nada de fato. Um padrão de projeto só vale a pena quando ele resolve um problema real de organização, extensão ou manutenção que já existe (ou que está claramente prestes a aparecer) — não como decoração.

---

## Exemplo

Ruim — uma sequência de `if` que cresce a cada forma de pagamento nova, misturando a decisão de "qual processar" com a lógica de cada processamento:

```js
function processarPagamento(forma, valor) {
  if (forma === 'cartao') {
    // 15 linhas de lógica de cartão
  } else if (forma === 'boleto') {
    // 15 linhas de lógica de boleto
  } else if (forma === 'pix') {
    // 15 linhas de lógica de pix
  }
  // a cada forma nova, essa função cresce e fica mais arriscada de editar
}
```

Toda vez que alguém precisa adicionar uma forma de pagamento, precisa editar essa mesma função gigante — e corre o risco de quebrar uma forma que já funcionava, só de tocar no arquivo.

Melhor — aplicando o padrão **Strategy**: cada forma de pagamento é uma função (ou objeto) separado, e a função principal só escolhe qual usar:

```js
const estrategiasPagamento = {
  cartao: processarCartao,
  boleto: processarBoleto,
  pix: processarPix,
};

function processarPagamento(forma, valor) {
  const estrategia = estrategiasPagamento[forma];
  if (!estrategia) throw new Error(`Forma de pagamento desconhecida: ${forma}`);
  return estrategia(valor);
}
```

Adicionar uma forma de pagamento nova agora significa escrever uma função nova e registrar no objeto — sem tocar nas formas que já existem e já estão testadas.

---

## Padrões úteis

```txt
Factory: cria objetos sem espalhar lógica de criação.
Strategy: troca comportamento sem vários ifs.
Adapter: adapta uma interface externa ao formato do sistema.
Repository: isola acesso a dados.
Observer: reage a eventos.
Decorator: adiciona comportamento sem alterar a classe principal.
Facade: simplifica acesso a um subsistema complexo.
```

---

## Quando usar

- quando existe variação real de comportamento (várias formas de pagamento, vários tipos de notificação);
- quando detalhes externos precisam ser isolados (uma API de terceiros que pode mudar ou ser trocada);
- quando uma responsabilidade está se repetindo em vários lugares do código;
- quando o código começa a depender demais de implementações concretas, dificultando testes e trocas.

---

## Quando evitar

- quando o problema é simples e provavelmente vai continuar simples;
- quando o padrão cria mais arquivos do que clareza — três arquivos pequenos podem ser piores que uma função direta;
- quando a equipe (ou você, sozinho) não entende bem a abstração que está criando;
- quando o padrão foi escolhido só "porque é bonito" ou porque apareceu num tutorial, sem resolver nada específico do seu problema.

---

## Erros comuns de quem está aprendendo

```txt
aplicar um padrão antes de existir o problema que ele resolve — por
  exemplo, criar uma Factory para um objeto que só é construído de
  um jeito, em um lugar só;
escolher o padrão pelo nome bonito, sem entender qual problema
  estrutural ele resolve;
empilhar padrões (Factory que cria Strategy que usa Adapter) quando
  o problema real cabia em uma função simples;
copiar a estrutura de um padrão de um tutorial sem adaptar os nomes
  para o vocabulário do seu próprio domínio — isso deixa o código
  com nomes genéricos como Manager, Handler, Processor que não dizem
  nada sobre o problema real.
```

---

## Checklist

- [ ] O padrão resolve um problema real?
- [ ] O código ficou mais claro?
- [ ] A abstração tem nome compreensível?
- [ ] O padrão não esconde regra importante?
- [ ] A equipe consegue manter essa estrutura?

---

## Para praticar

Procure no seu projeto uma sequência de `if`/`else if` (ou `switch`) que decide um comportamento diferente para cada caso (forma de pagamento, tipo de notificação, tipo de usuário). Se a lista tem mais de duas ou três opções e cada opção tem uma lógica própria, reescreva usando o padrão Strategy do exemplo acima: uma função (ou objeto) por comportamento, e uma função principal que só escolhe qual usar.

---

## Ver também / próxima aula

[checklist-qualidade.md](../04-qualidade-e-testes/checklist-qualidade.md) (próxima aula) — depois de organizar o design do código, o próximo passo é verificar se a entrega está pronta de ponta a ponta. Ver também: [solid.md](solid.md), [coesao-acoplamento.md](coesao-acoplamento.md).
