# TDD (Test-Driven Development)

## Por que isso importa

Quando você escreve o código primeiro e o teste depois, o teste tende a só confirmar o que o código já faz — inclusive os bugs. Quando você escreve o teste primeiro, é obrigado a decidir, antes de qualquer linha de implementação, o que a função deve receber e o que deve devolver. Isso muda a ordem do raciocínio: em vez de "vou escrever e depois ver se funciona", você passa a "vou decidir o que é 'funcionar' antes de escrever".

TDD não é sobre ter mais testes no projeto. É sobre usar o teste como ferramenta de design, não só como ferramenta de verificação.

---

## O ciclo

```txt
Red:      escrever um teste que falha, descrevendo o comportamento esperado.
Green:    escrever o código mínimo que faz o teste passar — sem se
          preocupar com elegância ainda.
Refactor: limpar o código (nomes, duplicação, responsabilidade) com o
          teste verde como rede de segurança.
```

Repetir em ciclos pequenos — minutos, não horas. Um ciclo longo (testar "a feature inteira" antes de rodar pela primeira vez) perde a vantagem do TDD, que é o feedback rápido.

---

## Exemplo passo a passo

Imagine que você precisa implementar uma função que calcula desconto, com a regra: desconto não pode deixar o valor final negativo.

**Red** — escreve o teste antes de qualquer implementação:

```js
test('aplica desconto sobre o valor base', () => {
  expect(calcularDesconto(100, 20)).toBe(80);
});

test('nunca deixa o resultado negativo', () => {
  expect(calcularDesconto(100, 150)).toBe(0);
});
```

Os dois testes falham agora — `calcularDesconto` nem existe ainda. Isso é esperado: é o "red".

**Green** — escreve o mínimo para os testes passarem:

```js
function calcularDesconto(valorBase, desconto) {
  const resultado = valorBase - desconto;
  return resultado < 0 ? 0 : resultado;
}
```

Roda os testes de novo. Os dois passam. Isso é o "green" — ainda não é sobre código bonito, é sobre código correto.

**Refactor** — agora que há rede de segurança, melhora a clareza se fizer sentido (nesse exemplo, o código já está simples; em um caso real seria aqui que você extrairia nomes melhores ou removeria duplicação). Roda os testes de novo depois de qualquer mudança, para confirmar que o comportamento não mudou.

---

## Quando vale aplicar com rigor

```txt
regra de negócio com lógica condicional real (cálculo, validação, decisão);
parsing/transformação de dados;
qualquer função pura onde entrada e saída são fáceis de enumerar;
correção de bug — escrever o teste que reproduz o bug antes de corrigir.
```

## Quando não forçar

```txt
prototipagem e exploração de UI ainda incerta;
integração com biblioteca/API externa que você ainda está descobrindo
  (explore manualmente primeiro, formalize teste depois que o contrato
  estiver claro — ver consciencia-de-abstracao.md);
código descartável (spike) que não vai para produção.
```

Forçar TDD em UI exploratória ou spike não economiza tempo — adiciona ciclo de manutenção a um código que vai ser jogado fora ou reescrito.

---

## Relação com a pirâmide de testes

TDD é uma forma de *escrever* teste; a [pirâmide de testes](piramide-de-testes.md) é sobre *que tipo* de teste escrever e em que proporção. Na prática, a maior parte do ciclo red-green-refactor acontece na base da pirâmide (testes unitários) — é onde o ciclo é rápido o suficiente para ser útil.

---

## Erros comuns de quem está aprendendo

```txt
escrever o teste depois e fingir que foi TDD — perde-se exatamente o
  benefício de decidir o comportamento antes de implementar;
testar detalhe de implementação em vez de comportamento (ex.: verificar
  que uma variável interna específica foi chamada, em vez de verificar
  o resultado) — esse teste quebra a cada refactor, mesmo sem bug;
pular o "refactor" e ficar só no "green" — o código funciona, mas a
  dívida técnica se acumula porque a limpeza nunca chega a acontecer;
escrever um teste grande demais de uma vez, cobrindo vários
  comportamentos — dificulta saber qual parte falhou e por quê.
```

---

## Checklist

- [ ] Para regra de negócio crítica, o teste foi escrito antes da implementação?
- [ ] O ciclo red-green-refactor está sendo respeitado (não só "green" sem refactor)?
- [ ] Bugs corrigidos ganharam teste de regressão antes da correção?
- [ ] TDD não está sendo forçado em prototipagem/spike descartável?
- [ ] O teste descreve comportamento, não detalhe de implementação (não quebra a cada refactor)?

---

## Para praticar

Escolha uma regra de negócio pequena do seu projeto que ainda não tem teste (ex.: uma validação, um cálculo). Antes de olhar a implementação atual:

1. Escreva 2-3 testes descrevendo o que essa regra deveria fazer, incluindo um caso de borda (valor zero, lista vazia, entrada inválida).
2. Rode os testes e confirme que falham (red).
3. Implemente o mínimo para passar (green).
4. Releia o código implementado e limpe o que precisar, rodando os testes a cada mudança (refactor).

---

## Ver também / próxima aula

[shift-left.md](shift-left.md) (próxima aula) — TDD é uma forma de "mover para a esquerda" a verificação de comportamento; shift left generaliza essa ideia para lint, segurança e revisão. Ver também: [piramide-de-testes.md](piramide-de-testes.md), [testabilidade.md](testabilidade.md).
