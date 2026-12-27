# DDD - Domain-Driven Design

## Por que isso importa

Já reparou como, num projeto real, o time de negócio chama uma coisa de "pedido" e o código chama de `Order`, mas com campos que não correspondem exatamente ao que o negócio entende por "pedido"? Esse descompasso de vocabulário não é só estético — é fonte de bug. Alguém implementa "cancelar pedido" pensando numa coisa, o time de negócio queria dizer outra, e os dois só descobrem a diferença quando o sistema já está em produção fazendo a coisa errada.

DDD (Domain-Driven Design) existe para reduzir esse descompasso: ele propõe construir o software a partir do entendimento profundo do domínio do negócio, usando o mesmo vocabulário que as pessoas do negócio usam.

---

## O que é, na prática

DDD não é apenas uma arquitetura — é uma forma de alinhar linguagem, regra e implementação, para que o código fale a mesma língua que o negócio fala.

```txt
Domínio: área de problema que o sistema resolve.
Entidade: objeto com identidade.
Value Object: objeto definido por valor.
Agregado: grupo de objetos tratados como unidade.
Repositório: abstração para persistência.
Serviço de domínio: regra que não pertence naturalmente a uma entidade.
Linguagem ubíqua: vocabulário compartilhado entre equipe e negócio.
Bounded Context: limite onde um modelo faz sentido.
```

Dois conceitos merecem atenção especial por serem mais confusos no início:

- **Entidade vs. Value Object**: uma entidade tem identidade própria (dois `Usuario` com o mesmo nome ainda são pessoas diferentes, identificadas por um ID). Um Value Object é definido inteiramente pelo seu valor (um `Endereco` com a mesma rua, número e cidade é o mesmo endereço, não importa "qual instância" é).
- **Linguagem ubíqua**: se o time de negócio fala em "reservar estoque" e o código tem uma função chamada `decrementarContador`, isso é uma falha de linguagem ubíqua — o nome no código deveria ser `reservarEstoque`, porque é assim que todo mundo no projeto (técnico ou não) entende a ação.

---

## Exemplo

Ruim — o código usa vocabulário técnico genérico, que não corresponde a como o negócio fala sobre o problema:

```js
function processar(item, valor) {
  if (item.qtd > 0) {
    item.qtd -= 1;
    return true;
  }
  return false;
}
```

Quem lê essa função não sabe se isso é sobre estoque, carrinho de compras ou outra coisa — e ninguém do time de negócio reconheceria essa lógica como "a regra de reserva de estoque" que eles descreveram numa reunião.

Melhor — o código usa o mesmo vocabulário que o negócio usa para descrever a regra:

```js
function reservarEstoque(produto, quantidadeDesejada) {
  if (produto.quantidadeDisponivel < quantidadeDesejada) {
    throw new EstoqueInsuficienteError(produto.id);
  }
  produto.quantidadeDisponivel -= quantidadeDesejada;
  return new ReservaDeEstoque(produto.id, quantidadeDesejada);
}
```

Agora, se alguém do time de negócio perguntar "o que acontece se eu tentar reservar mais do que tem em estoque?", a resposta está literalmente escrita no código, com o mesmo nome que a pergunta usa.

---

## Quando vale a pena

- quando há regra de negócio rica (várias condições, exceções, fluxos diferentes para casos parecidos);
- quando os termos do negócio importam e são usados com frequência por pessoas não técnicas;
- quando há muitos fluxos e exceções que um modelo simples de CRUD não capturaria bem;
- quando diferentes áreas do mesmo sistema usam conceitos parecidos com sentidos diferentes (ex.: "cliente" significa uma coisa no setor de vendas e outra no setor de cobrança) — isso é justamente o que o conceito de Bounded Context resolve.

## Quando pode ser exagero

- site simples;
- CRUD muito básico, sem regra de negócio relevante além de salvar e listar;
- projeto pequeno sem regra complexa;
- equipe sem maturidade para manter os conceitos — DDD aplicado mal (agregados gigantes, linguagem ubíqua que ninguém manteve) é pior do que não usar DDD.

---

## Erros comuns de quem está aprendendo

```txt
aplicar todos os conceitos de DDD (agregado, bounded context, value
  object) num projeto pequeno, gerando mais estrutura do que regra
  de negócio para justificar;
copiar o vocabulário do banco de dados para o código, em vez de
  copiar o vocabulário que o negócio usa — isso inverte a ordem que
  o DDD propõe;
criar uma "Entidade" para tudo, mesmo objetos que são claramente
  definidos por valor (datas, endereços, intervalos de preço);
tratar DDD como sinônimo de Arquitetura Hexagonal ou Arquitetura
  Limpa — são ideias complementares, mas DDD é sobre modelar o
  domínio, não sobre como organizar pastas e camadas.
```

---

## Checklist

- [ ] Os nomes do código refletem o vocabulário do negócio?
- [ ] As regras importantes estão explícitas?
- [ ] Existem limites claros entre contextos?
- [ ] O modelo evita depender de detalhes técnicos?
- [ ] O domínio é compreensível por alguém do negócio?

---

## Para praticar

Escolha uma função ou classe do seu projeto com nome genérico (`processar`, `handle`, `Manager`, `Service` sem qualificação).

1. Pergunte: como alguém do negócio (não técnico) descreveria o que essa função faz, em uma frase?
2. Renomeie a função e suas variáveis internas para usar esse vocabulário.
3. Verifique se a regra de negócio embutida nela já está explícita no nome novo, ou se ainda está escondida dentro de um `if` genérico.

---

## Ver também / próxima aula

[modelagem-de-dados.md](modelagem-de-dados.md) (próxima aula) — depois de entender o vocabulário e as regras do domínio, o próximo passo é decidir como esses dados são armazenados e estruturados. Ver também: [arquitetura-hexagonal.md](arquitetura-hexagonal.md), [arquitetura-limpa.md](arquitetura-limpa.md).
