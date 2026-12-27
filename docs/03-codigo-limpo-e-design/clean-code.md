# Clean Code

## Por que isso importa

Você vai gastar muito mais tempo lendo código do que escrevendo. Quando você volta a um trecho duas semanas depois — ou quando outra pessoa abre seu arquivo pela primeira vez — o código precisa explicar a si mesmo. Se a única forma de entender uma função é rodar o debugger e seguir o fluxo linha a linha, esse código tem um custo escondido: cada mudança futura vai demorar mais e vai ter mais chance de introduzir um bug.

Clean Code não é sobre deixar o código "bonito". É sobre reduzir o tempo e o risco de mudar esse código depois.

---

## O que é, na prática

Clean Code é um conjunto de hábitos de escrita que tornam o código mais fácil de ler, entender e modificar:

- **nomes revelam intenção** — quem lê não precisa adivinhar o que uma variável ou função faz;
- **funções pequenas e focadas** — cada função faz uma coisa e faz bem;
- **comentários explicam decisões, não repetem o código** — se o comentário só descreve o que a linha de baixo já mostra, ele não ajuda;
- **erros são tratados de forma explícita** — o código não finge que nada vai dar errado;
- **regras de negócio ficam fáceis de localizar** — não espalhadas por cinco arquivos diferentes;
- **dependências são claras** — quem lê a função entende de onde vêm os dados que ela usa.

Nenhuma dessas regras é absoluta. O teste real é sempre: *outra pessoa, sem o contexto que está na sua cabeça agora, consegue entender isso?*

---

## Exemplo

Ruim — os nomes não dizem nada sobre o que a função faz, e o parâmetro `z` esconde uma decisão importante:

```js
function calc(x, y, z) {
  if (z === 1) return x + y;
  if (z === 2) return x - y;
  return 0;
}
```

Quem lê essa função precisa descobrir, por tentativa, o que `z === 1` significa. Melhor: dividir em duas funções com nome que já responde a pergunta "o que isso faz?":

```js
function calcularTotal(valorBase, taxa) {
  return valorBase + taxa;
}

function calcularDesconto(valorBase, desconto) {
  return valorBase - desconto;
}
```

Ninguém precisa ler o corpo da função para saber o que ela retorna — o nome já contou a história.

---

## Nomes

Nomes são a primeira (e às vezes a única) documentação que alguém vai ler.

- [ ] O nome revela o propósito, sem precisar de comentário ao lado?
- [ ] Evita abreviação que só faz sentido pra quem escreveu (`qtd`, `flg`, `tmp2`)?
- [ ] Está coerente com o vocabulário já usado no resto do projeto?

---

## Funções pequenas

Uma função deve fazer uma coisa principal, e fazer bem. Sinais de que uma função cresceu demais:

```txt
função longa demais para caber numa tela
muitos níveis de if encaixados
muitos parâmetros (mais de 3-4 já é sinal de alerta)
mistura validação, regra de negócio, acesso a banco e formatação de resposta
nome genérico como processar(), executar(), handle() — não diz o que processa
```

Quando você reconhecer dois ou três desses sinais juntos, é hora de dividir a função.

---

## Tratamento de erros

- validar entradas o mais cedo possível, antes de seguir com a lógica;
- retornar mensagens úteis para quem chamou a função (humano ou outro código);
- não vazar detalhes internos (stack trace, query SQL) para quem está fora do sistema;
- registrar informação suficiente para diagnosticar o problema depois;
- diferenciar erro esperado (usuário digitou e-mail inválido) de erro inesperado (banco caiu) — o tratamento de cada um é diferente.

---

## Refatoração

Refatorar é melhorar a estrutura interna do código sem mudar o que ele faz por fora. Antes de refatorar:

- tenha testes (ou pelo menos um checklist manual) que comprovem o comportamento atual;
- entenda esse comportamento antes de tocar nele — refatorar sem entender é reescrever no escuro;
- faça mudanças pequenas, uma de cada vez;
- valide depois de cada etapa, não só no final.

O passo de "refactor" do ciclo de [TDD](../04-qualidade-e-testes/tdd.md) é exatamente isso, só que com o teste já escrito como rede de segurança em vez de um checklist manual.

---

## Erros comuns de quem está aprendendo

```txt
confundir "código pequeno" com "código limpo" — uma função pequena ainda
  pode ter nome ruim ou esconder uma regra de negócio importante;
comentar o que o código já diz ("// soma x e y" acima de uma soma),
  em vez de comentar o porquê de uma decisão não óbvia;
tentar deixar tudo "perfeito" antes de funcionar — primeiro funcione,
  depois limpe (é literalmente o "refactor" depois do "green" no TDD);
refatorar sem ter como verificar se o comportamento continua igual.
```

---

## Checklist

- [ ] O código pode ser lido sem decifração?
- [ ] Os nomes são específicos e revelam intenção?
- [ ] Funções fazem uma coisa principal?
- [ ] Não há comentários que só repetem o que o código já diz?
- [ ] Não há duplicação perigosa (a mesma regra escrita em dois lugares que podem divergir)?
- [ ] O fluxo principal é visível sem precisar pular entre muitos arquivos?
- [ ] Entradas são validadas e erros são tratados de forma previsível?
- [ ] Outra pessoa conseguiria dar manutenção nisso sem te perguntar nada?

---

## Para praticar

Pegue uma função do seu projeto atual com mais de 20 linhas. Sem mudar o comportamento dela, tente:

1. Dar um nome melhor para ela e para suas variáveis internas.
2. Identificar se ela faz mais de uma coisa — se sim, separar em duas funções menores.
3. Rodar o que já existir de teste (ou testar manualmente) antes e depois, para confirmar que nada quebrou.

---

## Ver também / próxima aula

[solid.md](solid.md) (próxima aula) — princípios mais estruturais para quando "função pequena" não é suficiente e o problema está na divisão de responsabilidades entre classes/módulos. Ver também: [tdd.md](../04-qualidade-e-testes/tdd.md), [shift-left.md](../04-qualidade-e-testes/shift-left.md).
