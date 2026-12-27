# Coesão e Acoplamento

## Por que isso importa

Você já deve ter visto (ou vai ver) um arquivo chamado `utils.js` ou `helpers.py` que, depois de alguns meses, tem 800 linhas e faz de tudo: formata data, calcula imposto, envia e-mail, valida CPF. Ninguém sabe mais o que está lá dentro sem abrir o arquivo inteiro. E quando você precisa mudar uma função de envio de e-mail, você se assusta: por que três telas completamente diferentes quebraram?

Isso acontece quando o código tem baixa coesão (coisas que não deveriam estar juntas, estão) e alto acoplamento (partes que deveriam ser independentes, dependem umas das outras). Os dois problemas se alimentam: módulos confusos tendem a criar dependências confusas. Entender esses dois conceitos ajuda a perceber, antes que o projeto vire um nó, onde separar e onde aproximar.

---

## O que é, na prática

**Coesão** mede o quanto as partes de um módulo (arquivo, classe, função) pertencem ao mesmo assunto. Um módulo com alta coesão é fácil de descrever em uma frase: "isso aqui cuida de autenticação". Um módulo com baixa coesão exige um "e também": "isso aqui cuida de autenticação... e também manda newsletter... e também gera relatório".

**Acoplamento** mede o quanto uma parte do sistema depende dos detalhes internos de outra. Baixo acoplamento significa que você pode trocar a implementação de uma parte sem precisar tocar nas outras. Alto acoplamento significa que uma mudança pequena em um lugar obriga você a revisar (ou quebra) vários lugares que, a princípio, não tinham nada a ver com a mudança.

O objetivo não é "zero acoplamento" — todo sistema tem partes que precisam se comunicar. O objetivo é que a dependência exista onde faz sentido (a tela depende da regra de negócio) e não onde não faz (a regra de negócio depende de como a tela está desenhada).

---

## Exemplo

Ruim — um módulo de autenticação que também resolve assuntos que não têm nada a ver com autenticação:

```js
// auth.js
function login(usuario, senha) { /* ... */ }
function logout(sessao) { /* ... */ }
function gerarRelatorioFinanceiroMensal() { /* ... */ } // o que isso faz aqui?
function enviarNewsletter(listaDeEmails) { /* ... */ }   // e isso?
```

Quem abre `auth.js` para entender login precisa rolar por funções de relatório e newsletter que não têm relação com autenticação. E se alguém alterar `enviarNewsletter` por engano enquanto edita esse arquivo, o risco de afetar login por acidente é maior — mesmo sem motivo.

Melhor — cada módulo cuida de um assunto, e a dependência entre eles é explícita:

```js
// auth.js — só autenticação
function login(usuario, senha) { /* ... */ }
function logout(sessao) { /* ... */ }

// relatorios.js — só relatório
function gerarRelatorioFinanceiroMensal() { /* ... */ }

// newsletter.js — só newsletter
function enviarNewsletter(listaDeEmails) { /* ... */ }
```

Agora, quem entra em `auth.js` sabe exatamente o que vai encontrar. E mudar `newsletter.js` não tem nenhuma chance de quebrar login.

---

## Erros comuns de quem está aprendendo

```txt
colocar toda função "genérica" dentro de utils.js/helpers.js só porque
  não soube em qual arquivo ela deveria estar — isso cria um módulo
  sem nenhum tema, e ele só cresce com o tempo;
confundir "está no mesmo arquivo" com "está relacionado" — duas
  funções podem estar no mesmo arquivo só por conveniência, sem terem
  nenhuma relação real de assunto;
fazer a regra de negócio chamar direto uma função de banco, de
  framework ou de UI, em vez de depender de algo mais abstrato — isso
  é alto acoplamento, mesmo que o código "funcione";
achar que separar em mais arquivos sempre resolve — se os arquivos
  novos ainda dependem fortemente um do outro, você só mudou onde o
  acoplamento mora, não removeu o problema.
```

---

## Checklist

- [ ] O módulo tem um tema claro?
- [ ] O módulo mistura responsabilidades distantes?
- [ ] Há dependência direta de detalhes que poderiam ser abstraídos?
- [ ] Uma mudança pequena exige alterar muitos arquivos?
- [ ] A regra de negócio está presa a framework, banco ou interface?

---

## Para praticar

Abra o maior arquivo "genérico" do seu projeto (`utils`, `helpers`, ou similar). Liste, em uma frase cada, o que cada função dentro dele faz. Se as frases não têm um tema em comum, escolha duas ou três funções que pertencem ao mesmo assunto e mova para um arquivo novo com nome específico (ex.: `validacao-cpf.js`). Você não precisa terminar a limpeza inteira — o objetivo é sentir, na prática, a diferença entre um módulo com tema e um módulo "caixa de tudo".

---

## Ver também / próxima aula

[solid.md](solid.md) — os princípios SOLID dão regras mais concretas para organizar responsabilidade e dependência, especialmente o **S** (responsabilidade única) e o **D** (inversão de dependência), que são versões formalizadas de coesão e acoplamento. Ver também: [padroes-de-projeto.md](padroes-de-projeto.md), [testabilidade.md](../04-qualidade-e-testes/testabilidade.md).
