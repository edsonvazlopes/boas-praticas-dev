# Arquitetura Limpa

## Por que isso importa

Imagine que você construiu um sistema todo em volta de um framework específico — funções de banco de dados chamadas direto dentro da regra de negócio, validação misturada com o código que desenha a tela. Funciona, até o dia em que você precisa trocar o banco, atualizar o framework para uma versão que mudou tudo, ou simplesmente testar uma regra de negócio sem precisar subir um banco de dados inteiro. Nesse momento você descobre que não dá para tocar em uma peça sem arrastar todas as outras.

Arquitetura Limpa existe para evitar exatamente esse tipo de armadilha: ela separa o que é regra de negócio (o que o sistema *faz*) do que é detalhe técnico (*como* ele faz, com qual banco, qual framework, qual biblioteca).

---

## O que é, na prática

Arquitetura Limpa é uma forma de organizar o código em camadas, onde a regra de negócio fica no centro e tudo que é "detalhe" (banco de dados, framework, interface, fila, API externa, provedor de autenticação) fica na borda, podendo ser trocado sem afetar o centro.

A ideia central é uma regra de dependência:

```txt
Regra de negócio não deve depender de detalhe técnico.
Detalhe técnico deve depender da regra ou de contratos definidos por ela.
```

Em outras palavras: o código que calcula o valor de um pedido não deveria precisar saber se os dados vêm do Postgres, do MongoDB ou de um arquivo CSV. Quem sabe disso é uma camada de fora, que entrega os dados já prontos para a regra de negócio usar.

---

## Camadas comuns

```txt
Entidades: conceitos centrais do domínio.
Casos de uso: ações importantes do sistema.
Interfaces/contratos: portas usadas pelos casos de uso.
Infraestrutura: banco, e-mail, storage, APIs externas.
Interface: telas, controllers, rotas, handlers.
```

A seta de dependência aponta sempre para dentro: a interface depende dos casos de uso, os casos de uso dependem das entidades — nunca o contrário.

---

## Exemplo

Ruim — a regra de negócio (calcular o total de um pedido com desconto) está misturada com o acesso direto ao banco e com o formato da resposta HTTP:

```js
app.post('/pedidos/:id/finalizar', async (req, res) => {
  const pedido = await db.query('SELECT * FROM pedidos WHERE id = $1', [req.params.id]);
  let total = pedido.valor;
  if (pedido.cupom) total = total * 0.9;
  await db.query('UPDATE pedidos SET status = $1, total = $2 WHERE id = $3', ['finalizado', total, pedido.id]);
  res.json({ total });
});
```

Para testar a regra "cupom dá 10% de desconto", é preciso subir um banco de dados real e simular uma requisição HTTP completa. Se um dia o projeto trocar de banco, essa regra de negócio precisa ser reescrita também — mesmo que a regra em si não tenha mudado.

Melhor — a regra de negócio vive isolada, e só recebe os dados de que precisa:

```js
// regra de negócio pura, sem banco e sem HTTP
function calcularTotalComDesconto(pedido) {
  return pedido.cupom ? pedido.valor * 0.9 : pedido.valor;
}

// camada de infraestrutura chama a regra, não o contrário
app.post('/pedidos/:id/finalizar', async (req, res) => {
  const pedido = await pedidoRepository.buscarPorId(req.params.id);
  const total = calcularTotalComDesconto(pedido);
  await pedidoRepository.finalizar(pedido.id, total);
  res.json({ total });
});
```

Agora `calcularTotalComDesconto` pode ser testada passando um objeto simples, sem banco, sem servidor HTTP — e ela continua igual se o banco mudar de Postgres para qualquer outra coisa.

---

## Benefícios

- facilita testes — a regra de negócio pode ser testada sem infraestrutura real;
- reduz dependência de framework — trocar de framework não significa reescrever a regra de negócio;
- protege regra de negócio — decisões importantes não ficam espalhadas em controllers e queries;
- melhora manutenção — fica mais fácil achar "onde está a regra que faz X";
- permite trocar infraestrutura (banco, fila, provedor) com menos impacto.

---

## Erros comuns de quem está aprendendo

```txt
achar que "Arquitetura Limpa" significa "muitas pastas e muitos
  arquivos" — o que importa é a direção da dependência, não a
  quantidade de camadas;
colocar lógica de banco de dados (query SQL, nome de tabela) dentro
  da função que representa a regra de negócio;
aplicar todas as camadas em um projeto pequeno (uma landing page,
  um CRUD simples) e gastar mais tempo organizando pastas do que
  resolvendo o problema real;
confundir "separar em camadas" com "criar uma interface para tudo"
  — só vale criar um contrato/porta onde existe uma chance real de
  troca de implementação.
```

---

## Checklist

- [ ] Regras de negócio estão separadas de framework?
- [ ] Casos de uso são fáceis de localizar?
- [ ] Banco e APIs externas estão isolados?
- [ ] Testes podem rodar sem infraestrutura real?
- [ ] A arquitetura não está complexa demais para o tamanho do projeto?

---

## Para praticar

Escolha uma função do seu projeto que mistura regra de negócio com acesso a banco de dados ou chamada HTTP (um controller que calcula algo importante, por exemplo).

1. Identifique qual parte é "regra de negócio pura" (cálculo, decisão, validação) e qual parte é "detalhe técnico" (query, request, resposta).
2. Extraia a regra de negócio para uma função separada, que recebe dados simples (números, objetos) e devolve um resultado — sem chamar banco ou rede.
3. Escreva um teste para essa função extraída, sem precisar de banco de dados real.

---

## Ver também / próxima aula

[arquitetura-hexagonal.md](arquitetura-hexagonal.md) (próxima aula) — uma forma específica de aplicar essa mesma ideia, usando o vocabulário de portas e adaptadores. Ver também: [ddd.md](ddd.md), [checklist-arquitetura.md](checklist-arquitetura.md), [coesao-acoplamento.md](../03-codigo-limpo-e-design/coesao-acoplamento.md).
