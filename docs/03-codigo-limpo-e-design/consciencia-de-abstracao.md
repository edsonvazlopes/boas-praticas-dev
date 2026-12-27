# Consciência de Abstração

## Por que isso importa

Em algum momento do seu projeto você vai instalar uma biblioteca, um ORM ou um framework e simplesmente confiar que ele "faz a coisa certa". Funciona, por meses. Até o dia em que algo dá errado em produção — uma query lenta, um timeout estranho, um comportamento que ninguém esperava — e você percebe que não tem ideia do que essa peça faz por dentro. Você só sabe usar a API dela. Nesse momento, depurar o problema fica muito mais difícil, porque você está tentando entender uma caixa-preta sob pressão.

Consciência de abstração é o hábito de saber, com alguma profundidade, o que cada dependência importante do seu projeto faz por baixo — antes que ela falhe, não depois.

---

## O que é, na prática

Toda dependência ou framework que você adota é um contrato que você não escreveu e não controla totalmente. Isso não é motivo para evitar frameworks — ninguém reescreve um banco de dados do zero. É motivo para saber exatamente o que está sendo delegado antes de confiar nisso para algo importante.

Existe uma diferença entre "usar uma abstração" e "confiar ciegamente numa abstração":

```txt
Usar:     eu sei que esse ORM gera SQL por baixo, sei mais ou menos
          que tipo de query ele gera para esse método, e sei como ver
          a query real se precisar depurar.
Confiar ciegamente: eu chamo o método, funciona no meu teste local,
          e nunca me perguntei o que acontece se o banco demorar
          5 segundos para responder.
```

Isso é diferente de [KISS](dry-kiss-yagni.md): KISS é sobre *a sua solução* ser simples. Consciência de abstração é sobre não delegar controle sem entender o que está sendo delegado — mesmo quando você está usando uma ferramenta complexa por baixo, de propósito.

---

## Exemplo

Ruim — usar um ORM sem saber o que ele gera, e descobrir o problema só em produção:

```js
// parece inofensivo
const pedidos = await Pedido.findAll({
  include: [Cliente, Itens, Pagamento],
});
```

Esse código "funciona" no ambiente de desenvolvimento, com 20 registros no banco. Em produção, com 200 mil pedidos, ele pode estar gerando uma query com vários `JOIN`s pesados, sem paginação, travando o banco para todo mundo. Quem escreveu isso nunca olhou o SQL gerado — só confiou que `include` "ia funcionar".

Melhor — antes de usar o recurso do ORM, ver o que ele gera:

```js
// ativar log de query no ambiente de desenvolvimento
// (Sequelize: logging: console.log / Prisma: log: ['query'])

const pedidos = await Pedido.findAll({
  include: [Cliente, Itens, Pagamento],
  limit: 50, // paginação, porque já vimos que sem isso o JOIN explode
});
```

A diferença não é o código em si — é que, antes de usar `include`, a pessoa verificou o SQL gerado, percebeu que sem paginação a query ficava pesada, e ajustou. Isso é consciência de abstração: usar o recurso, mas sabendo o preço dele.

---

## Perguntas antes de confiar numa abstração

```txt
O que essa biblioteca/ORM/middleware faz de fato, por baixo?
Quais são os valores padrão (timeout, retry, pool de conexão, cache)?
O que acontece quando ela falha — falha silenciosa ou explícita?
Dá para ver o que ela gera (SQL, request, log) quando preciso depurar?
Existe uma saída de emergência (raw query, fetch direto) se a abstração travar?
```

Se a resposta para "dá para ver o que ela gera" for não, isso é um risco conhecido, não um detalhe menor.

---

## Antes de adicionar uma dependência nova

```txt
O problema é grande o suficiente para justificar uma dependência,
  ou a plataforma/linguagem já resolve isso nativamente?
Quantas dependências transitivas ela traz junto?
Ela é mantida ativamente? Quando foi o último release?
O que acontece se ela for descontinuada — dá para trocar sem reescrever tudo?
```

Preferir a biblioteca padrão ou um recurso nativo da plataforma quando o problema é pequeno reduz superfície de risco — tanto de bug quanto de segurança (ver [supply-chain-security.md](../02-seguranca-appsec/supply-chain-security.md)).

---

## Na prática

- ler a documentação do que um ORM gera (não assumir que a query está otimizada);
- saber o timeout e a política de retry padrão de qualquer cliente HTTP/banco usado;
- não copiar boilerplate de um tutorial sem entender cada linha;
- testar o comportamento de falha de uma dependência crítica, não só o caminho feliz (ver [testes-contrato-resiliencia.md](../04-qualidade-e-testes/testes-contrato-resiliencia.md));
- documentar decisões de framework/biblioteca relevantes como ADR (ver [adr-decisoes-arquiteturais.md](../01-arquitetura-e-dados/adr-decisoes-arquiteturais.md)), incluindo o que se abriu mão de controlar.

---

## Erros comuns de quem está aprendendo

```txt
copiar código de um tutorial ou de uma IA e colar sem entender o que
  cada linha faz — funciona até o dia em que precisa mudar algo e
  ninguém sabe por onde começar;
achar que "biblioteca popular" significa "sem risco" — popularidade
  não garante que ela se encaixa no seu caso, nem que ela vai
  continuar mantida;
nunca ter olhado o que uma chamada de rede ou de banco realmente
  faz por baixo (quantas queries, quanto tempo, quanto retorna) até
  o sistema ficar lento em produção;
adicionar uma dependência pesada para resolver um problema pequeno
  que a própria linguagem já resolve com poucas linhas.
```

---

## Checklist

- [ ] Para as dependências centrais do projeto, sei o que elas fazem por baixo, não só a API que exponho?
- [ ] Sei os valores padrão (timeout, retry, cache) das integrações críticas?
- [ ] Existe uma saída de emergência se a abstração principal falhar ou for descontinuada?
- [ ] Dependências novas foram avaliadas quanto a necessidade real, não só conveniência?
- [ ] As decisões de adotar uma abstração complexa estão documentadas (ADR), com o trade-off explícito?

---

## Para praticar

Escolha a dependência mais importante do seu projeto (o ORM, o framework web, o cliente HTTP). Responda, sem consultar a documentação primeiro: o que ela faz quando uma chamada falha? Ela tenta de novo automaticamente? Depois, vá à documentação oficial e confirme a resposta. Se a resposta real for diferente do que você imaginou, isso é exatamente o tipo de lacuna que esse hábito serve para fechar.

---

## Ver também / próxima aula

[dry-kiss-yagni.md](dry-kiss-yagni.md) (próxima aula) — KISS ajuda a decidir o quão simples a sua própria solução deve ser; aqui o foco é a simplicidade (ou complexidade) das ferramentas que você decide adotar. Ver também: [solid.md](solid.md), [testes-contrato-resiliencia.md](../04-qualidade-e-testes/testes-contrato-resiliencia.md).
