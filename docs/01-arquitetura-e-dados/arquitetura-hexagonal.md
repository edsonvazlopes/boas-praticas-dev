# Arquitetura Hexagonal

## Por que isso importa

Pense num sistema que, para testar a regra "não pode cadastrar dois usuários com o mesmo e-mail", precisa subir um banco de dados de verdade, mandar uma requisição HTTP de verdade e esperar uma resposta. Esse teste demora segundos, às vezes falha por motivo que não tem nada a ver com a regra (o banco de teste estava fora do ar) e ninguém quer rodar ele com frequência. O problema não é o teste — é que a regra de negócio está amarrada à infraestrutura.

Arquitetura Hexagonal (também chamada de Ports and Adapters, "portas e adaptadores") existe para resolver esse tipo de amarração: ela coloca o domínio no centro e trata banco de dados, APIs e interface como peças que podem ser plugadas e trocadas.

---

## O que é, na prática

A ideia central é que o núcleo do sistema (o domínio) define **portas** — contratos do tipo "eu preciso de algo que salve um usuário" ou "eu preciso de algo que envie um e-mail" — sem dizer *como* isso é feito. Quem implementa esse contrato são os **adaptadores**: pedaços de código que conectam o domínio a um banco específico, uma API específica, uma fila específica.

```txt
Domínio: regra central.
Portas: contratos que o domínio usa ou expõe.
Adaptadores: implementações concretas para banco, HTTP, e-mail, fila etc.
```

O nome "hexagonal" vem só da forma como esse desenho costuma ser desenhado (um hexágono no meio, com adaptadores ao redor) — não tem nada de mágico no número seis. O que importa é a ideia: o domínio não conhece os adaptadores, mas os adaptadores conhecem o domínio.

---

## Exemplo

```txt
Caso de uso: CriarUsuario
Porta: UsuarioRepository
Adaptador: PostgresUsuarioRepository
Interface: rota POST /usuarios
```

Em código, isso significa que o caso de uso `CriarUsuario` depende de uma interface chamada `UsuarioRepository` (a porta), não de um cliente de banco específico:

```js
// porta — contrato que o domínio define, sem saber a implementação
// interface UsuarioRepository { salvar(usuario), buscarPorEmail(email) }

// caso de uso — só conhece a porta, não o banco real
function criarUsuario(usuarioRepository, dadosUsuario) {
  const existente = usuarioRepository.buscarPorEmail(dadosUsuario.email);
  if (existente) throw new Error('E-mail já cadastrado');
  return usuarioRepository.salvar(dadosUsuario);
}

// adaptador — implementação concreta para Postgres
class PostgresUsuarioRepository {
  async buscarPorEmail(email) { /* query real no Postgres */ }
  async salvar(usuario) { /* insert real no Postgres */ }
}
```

Para testar `criarUsuario`, basta criar um adaptador falso em memória (um objeto com `buscarPorEmail` e `salvar` que guardam dados num array) — sem subir banco nenhum. O teste fica rápido e só falha quando a regra de negócio realmente quebra.

---

## Quando usar

- sistemas com regra de negócio relevante;
- aplicações que precisam ser testáveis sem depender de infraestrutura real;
- projetos que podem trocar infraestrutura no futuro (mudar de banco, trocar provedor de e-mail);
- sistemas que integram muitos serviços externos, onde isolar cada integração evita que uma mudança externa quebre o domínio inteiro.

Para um CRUD simples ou um site institucional, esse nível de separação costuma ser desproporcional ao problema — ver [arquitetura-limpa.md](arquitetura-limpa.md), que traz a mesma ideia de forma mais geral.

---

## Erros comuns de quem está aprendendo

```txt
criar uma "porta" para tudo, mesmo coisas que nunca vão trocar de
  implementação — isso gera código extra sem benefício real;
implementar o adaptador antes da porta, e moldar o contrato em
  torno da ferramenta específica (ex.: o método já recebe um
  formato que só faz sentido para aquele banco específico);
deixar a regra de negócio chamar o adaptador diretamente (ex.:
  importar o cliente do Postgres dentro do caso de uso), quebrando
  a separação que a arquitetura deveria garantir;
achar que "hexagonal" é sobre desenhar diagramas bonitos — o que
  importa é o teste: a regra de negócio roda sem precisar de banco
  ou rede de verdade?
```

---

## Checklist

- [ ] O domínio está no centro?
- [ ] Banco, HTTP e serviços externos estão fora do domínio?
- [ ] Existem contratos claros?
- [ ] Adaptadores podem ser trocados?
- [ ] Testes podem usar implementações falsas?

---

## Para praticar

Escolha uma função do seu projeto que acessa banco de dados diretamente dentro da regra de negócio (por exemplo, uma função que valida algo e, no meio do caminho, chama o banco).

1. Defina uma "porta": uma função ou interface simples que descreve o que a regra de negócio precisa (ex.: `buscarPorId(id)`), sem mencionar o banco.
2. Crie um adaptador falso em memória que implementa essa porta com um array ou objeto simples.
3. Escreva um teste para a regra de negócio usando o adaptador falso, sem tocar no banco real.

---

## Ver também / próxima aula

[ddd.md](ddd.md) (próxima aula) — Domain-Driven Design aprofunda como modelar esse domínio que fica no centro do hexágono. Ver também: [arquitetura-limpa.md](arquitetura-limpa.md), [checklist-arquitetura.md](checklist-arquitetura.md).
