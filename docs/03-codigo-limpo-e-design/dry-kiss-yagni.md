# DRY, KISS e YAGNI

## Por que isso importa

Existem dois erros opostos que todo desenvolvedor comete em algum momento. O primeiro: copiar e colar a mesma regra de negócio em três lugares diferentes, e meses depois corrigir um bug em apenas dois deles — porque ninguém lembrava que existia uma terceira cópia. O segundo: construir uma estrutura genérica, com configuração, plugins e camadas extras, para um problema que só precisava de uma função simples — e que ninguém nunca usou no modo "avançado" que você preparou.

DRY, KISS e YAGNI são três princípios pequenos que ajudam a evitar os dois erros: nem duplicar demais, nem complicar demais.

---

## O que é, na prática

**DRY** significa "Don't Repeat Yourself" (não se repita). A ideia é evitar que a mesma regra, conhecimento ou decisão esteja escrita em mais de um lugar — porque, se ela mudar, alguém vai esquecer de atualizar todas as cópias.

**KISS** significa "Keep It Simple" (mantenha simples). Uma solução simples é mais fácil de entender, testar e corrigir do que uma solução elaborada. Simplicidade não é fazer de qualquer jeito — é resolver o problema com o menor grau de complexidade necessário, nem mais, nem menos.

**YAGNI** significa "You Aren't Gonna Need It" (você não vai precisar disso). É o aviso contra construir funcionalidades, camadas ou configurações "para o futuro", quando ninguém pediu isso e não há nenhum sinal concreto de que vai ser necessário.

Os três se reforçam: evitar duplicação sem exagerar na abstração (DRY com KISS), e não construir generalidade antecipada para um problema que ainda não existe (YAGNI).

---

## Exemplo

Ruim — duplicação de regra de negócio em dois lugares, que vão divergir com o tempo:

```js
// no carrinho de compras
const totalComDesconto = valorBase - (valorBase * 0.1);

// na tela de checkout, escrito de novo, separado
const totalFinal = valorBase - (valorBase * 0.1);
```

Quando a regra de desconto mudar de 10% para 15%, é fácil esquecer de atualizar um dos dois lugares — e o carrinho vai mostrar um valor diferente do checkout.

Também ruim — o oposto: tentar generalizar demais um caso simples, "pensando no futuro":

```js
// criar todo esse mecanismo de regras configuráveis
// para uma única regra de desconto que existe hoje
function aplicarRegra(regra, valor, contexto, opcoes = {}) {
  const estrategia = ESTRATEGIAS[regra.tipo];
  return estrategia.executar(valor, regra.parametros, contexto, opcoes);
}
```

Ninguém pediu múltiplos tipos de regra configurável. Hoje existe uma regra: 10% de desconto. Esse código antecipa uma necessidade que pode nunca aparecer, e já fica mais difícil de entender do que o problema real.

Melhor — uma única função, com nome claro, chamada nos dois lugares:

```js
function calcularTotalComDesconto(valorBase, percentualDesconto = 0.1) {
  return valorBase - (valorBase * percentualDesconto);
}
```

Se a regra mudar, muda em um lugar só. Se amanhã surgir uma necessidade real de mais de um tipo de desconto, você generaliza nesse momento — com um caso real para basear a decisão, não uma suposição.

---

## Cuidado: nem toda repetição é duplicação real

Duas linhas parecidas hoje não significam, necessariamente, a mesma regra. Às vezes são coisas que coincidem por acaso, mas que podem mudar por motivos completamente diferentes no futuro. Forçar essas duas coisas a compartilhar uma única função pode criar uma dependência artificial — uma mudança em um caso de uso passa a afetar o outro, mesmo que conceitualmente eles não tenham relação.

```txt
Pergunta antes de unificar:
Essas duas coisas são a mesma regra de negócio, ou só estão
  parecidas por coincidência neste momento?
Se uma mudar, a outra deveria mudar junto?
```

Se a resposta for "não, elas mudam por motivos diferentes", deixe duplicado — é mais seguro do que unificar errado.

---

## Erros comuns de quem está aprendendo

```txt
extrair uma função genérica na primeira vez que vê duas linhas
  parecidas, sem checar se são de fato a mesma regra de negócio;
construir configuração, plugin ou parâmetro extra "para o caso de
  precisar no futuro" — sem nenhum pedido ou sinal real disso hoje;
copiar e colar uma regra de negócio importante (cálculo, validação)
  em mais de um arquivo, achando que vai lembrar de manter os dois
  sincronizados depois;
confundir "simples" com "sem estrutura" — KISS não significa pular
  validação ou tratamento de erro, significa não adicionar
  complexidade que o problema não pede.
```

---

## Checklist

- [ ] Existe duplicação de regra de negócio?
- [ ] A abstração criada realmente reduz complexidade?
- [ ] A solução está mais complicada que o problema?
- [ ] Alguma funcionalidade foi criada sem necessidade atual?
- [ ] O código pode ser simplificado sem perder clareza?

---

## Para praticar

Procure no seu projeto duas funções ou trechos de código que fazem quase a mesma coisa (uma validação repetida, um cálculo parecido). Pergunte: são a mesma regra de negócio, ou só parecidas por coincidência? Se forem a mesma regra, una em uma função só e troque as duas chamadas. Se forem coincidência, documente em um comentário curto por que decidiu manter separado.

---

## Ver também / próxima aula

[padroes-de-projeto.md](padroes-de-projeto.md) (próxima aula) — padrões de projeto são abstrações reconhecidas; KISS e YAGNI ajudam a decidir se um padrão resolve um problema real ou só adiciona complexidade. Ver também: [consciencia-de-abstracao.md](consciencia-de-abstracao.md) — KISS é sobre sua solução ser simples; consciência de abstração é sobre entender o que você está delegando para algo que não escreveu.
