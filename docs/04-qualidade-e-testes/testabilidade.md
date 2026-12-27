# Testabilidade

## Por que isso importa

Já tentou escrever um teste para uma função e travou porque ela chama o banco de dados direto, ou usa `new Date()` no meio do cálculo, ou depende de uma variável global que muda dependendo de quem rodou o código antes? Quando isso acontece, o problema raramente é "eu não sei escrever teste" — o problema é que a função foi desenhada de um jeito que dificulta testar, mesmo antes de qualquer teste ser escrito.

Testabilidade é uma consequência de bom design, não uma camada extra que você adiciona depois. Código fácil de testar tende a ser também código mais fácil de entender e reaproveitar — e o caminho inverso também é verdadeiro: se está difícil de testar, normalmente há um problema de design escondido ali.

---

## O que é, na prática

Testabilidade é o quanto uma parte do código pode ser verificada de forma isolada, rápida e previsível — sem precisar de banco de dados real, rede, ou de rodar o sistema inteiro para checar uma regra pequena.

O segredo está em separar dois tipos de código: a regra de negócio pura (que recebe dados, decide algo e devolve um resultado, sem tocar em nada externo) e o código de borda (banco, API externa, sistema de arquivos, relógio do sistema). Quando esses dois tipos ficam misturados, testar a regra de negócio obriga você a também lidar com o código de borda — e é aí que o teste fica lento, frágil ou simplesmente difícil de escrever.

---

## Exemplo

Ruim — a regra de negócio (calcular se um pedido pode ganhar desconto de aniversário) está misturada com acesso a banco e hora do sistema:

```js
async function calcularDescontoAniversario(usuarioId) {
  const usuario = await db.usuarios.findById(usuarioId); // acesso a banco
  const hoje = new Date(); // hora do sistema, fora de controle
  if (usuario.aniversario.getMonth() === hoje.getMonth() &&
      usuario.aniversario.getDate() === hoje.getDate()) {
    return 0.2;
  }
  return 0;
}
```

Para testar essa função, você precisa de um banco de dados rodando (ou simulado) e precisa controlar a data do sistema. O teste fica pesado para escrever, e instável: ele só passa se rodar no dia exato do aniversário simulado.

Melhor — a regra pura separada do acesso a dados e da hora:

```js
function calcularDescontoAniversario(aniversario, hoje) {
  if (aniversario.getMonth() === hoje.getMonth() &&
      aniversario.getDate() === hoje.getDate()) {
    return 0.2;
  }
  return 0;
}

// quem chama é responsável por buscar o usuário e a data atual
const usuario = await db.usuarios.findById(usuarioId);
const desconto = calcularDescontoAniversario(usuario.aniversario, new Date());
```

Agora o teste da regra de negócio é direto: você passa duas datas e verifica o resultado, sem precisar de banco nem de controlar o relógio do sistema:

```js
test('aplica desconto se hoje é aniversário', () => {
  const aniversario = new Date('1990-06-21');
  const hoje = new Date('2026-06-21');
  expect(calcularDescontoAniversario(aniversario, hoje)).toBe(0.2);
});
```

---

## Sinais de código difícil de testar

```txt
depende diretamente de banco
depende diretamente de API externa
usa data/hora global sem controle
mistura regra de negócio com interface
usa variáveis globais demais
```

Prefira injetar dependências, separar regras puras (sem efeito colateral) de código de borda (banco, API, UI), e criar testes para os comportamentos importantes — não para tudo, mas para o que tem risco real de quebrar.

Ver também: [coesão e acoplamento](../03-codigo-limpo-e-design/coesao-acoplamento.md) e [pirâmide de testes](piramide-de-testes.md).

---

## Erros comuns de quem está aprendendo

```txt
achar que "função difícil de testar" significa "preciso de uma
  ferramenta de mock mais poderosa" — geralmente o problema é a
  função misturar responsabilidades, e a solução é separar, não
  mockar mais coisas;
usar new Date(), Math.random() ou variável de ambiente direto no
  meio da regra de negócio, sem nenhuma forma de controlar esses
  valores durante o teste;
escrever a regra de negócio já esperando receber um objeto inteiro
  do banco de dados, em vez de receber só os dados que ela
  realmente precisa para decidir algo;
testar só o caminho feliz porque o caminho de erro depende de
  simular uma falha de rede ou banco difícil de reproduzir — sinal
  de que a função deveria isolar melhor essa dependência.
```

---

## Checklist

- [ ] Regras de negócio estão separadas de banco, API externa e UI?
- [ ] Dependências externas podem ser substituídas em teste (injeção)?
- [ ] O comportamento principal tem teste?
- [ ] Casos de erro foram considerados em teste?
- [ ] Datas, IDs e aleatoriedade são controláveis em teste?

---

## Para praticar

Escolha uma função do seu projeto que hoje é difícil (ou impossível) de testar isoladamente, porque depende de banco, rede ou data do sistema. Reescreva separando a parte de decisão (regra pura) da parte que busca os dados. Depois, escreva um teste para a regra pura, passando os valores direto — sem precisar de banco nem de mock complicado.

---

## Ver também / próxima aula

[testes-unitarios-integracao-e2e.md](testes-unitarios-integracao-e2e.md) (próxima aula) — depois de entender o que torna o código testável, vale entender qual tipo de teste escrever para cada situação. Ver também: [piramide-de-testes.md](piramide-de-testes.md), [coesao-acoplamento.md](../03-codigo-limpo-e-design/coesao-acoplamento.md).
