# Code Review

## Por que isso importa

Quem escreve um código fica cego para os próprios erros — não porque é descuidado, mas porque já decidiu, na cabeça, que aquele jeito de resolver o problema é o certo. Uma segunda pessoa, olhando de fora, percebe coisas que quem escreveu não vê mais: um caso de erro esquecido, um nome confuso, uma regra de segurança que ficou só na tela e não no servidor. Code review é essa segunda olhada, antes do código chegar em produção.

Sem revisão, o primeiro lugar onde um problema aparece costuma ser produção — com usuário real, dado real, e mais gente envolvida para corrigir do que precisaria.

---

## O que é, na prática

Code review é uma prática de colaboração para melhorar qualidade, segurança e manutenção do código antes que ele seja integrado ao projeto. Alguém que não escreveu aquele código específico — ou até a própria pessoa, revisando depois de um intervalo — lê a mudança proposta e comenta o que encontrar.

O ponto mais importante de entender: code review não é caça ao erro pessoal. Não é uma forma de apontar que "você fez errado" — é uma revisão técnica do produto. O comentário é sobre o código, não sobre quem escreveu. Equipes que tratam review como ataque pessoal acabam evitando pedir review, e perdem o benefício inteiro da prática.

---

## Exemplo

Ruim — um comentário de revisão vago e pessoal, que não ajuda quem recebeu:

```txt
Esse código está confuso. Reescreve.
```

Quem recebe esse comentário não sabe o que exatamente está confuso, nem o que mudar. Parece também uma crítica à pessoa, não ao código.

Melhor — um comentário específico, que aponta o problema técnico e sugere uma direção:

```txt
Essa função `processar()` faz três coisas (valida, salva e envia
e-mail) — fica difícil testar cada parte separada. Que acha de
dividir em `validar()`, `salvar()` e `notificar()`? Aí cada uma
pode ter teste próprio.
```

A diferença não é só educação — é que o segundo comentário diz exatamente o que observar, por que isso é um problema, e dá um caminho concreto para resolver. Quem recebe sabe o que fazer a seguir.

---

## O que observar

- clareza;
- escopo;
- segurança;
- testes;
- impacto em produção;
- aderência ao padrão do projeto;
- documentação necessária;
- simplicidade da solução.

---

## Boas perguntas

```txt
Essa alteração resolve o problema certo?
Existe caso de erro não tratado?
O código ficou mais difícil de manter?
Há risco de segurança?
Há teste suficiente para o risco?
```

---

## Erros comuns de quem está aprendendo

```txt
escrever comentário vago ("está errado", "não gostei") sem explicar
  o que especificamente está errado e por quê;
tratar o comentário do revisor como ataque pessoal, em vez de
  feedback sobre o código — e parar de pedir review por isso;
revisar só o estilo (espaçamento, nome de variável) e não olhar
  para a lógica, os casos de erro ou o risco de segurança;
aprovar uma mudança grande "por confiança", sem realmente ler o
  código — isso anula o propósito do review;
abrir um pull request gigante, misturando várias mudanças não
  relacionadas — fica quase impossível revisar com atenção.
```

---

## Checklist

### Clareza

- [ ] O objetivo da alteração está claro.
- [ ] Os nomes de variáveis, funções e arquivos são compreensíveis.
- [ ] O código evita lógica desnecessariamente complexa.
- [ ] Comentários existem apenas onde ajudam.

### Estrutura

- [ ] A responsabilidade está no lugar correto.
- [ ] Não há duplicação relevante.
- [ ] A alteração respeita o padrão do projeto.
- [ ] Não foram feitos refactors fora do escopo sem necessidade.

### Segurança

- [ ] Entradas de usuário são validadas.
- [ ] Permissões são verificadas no servidor.
- [ ] Segredos não aparecem no código.
- [ ] Logs não expõem dados sensíveis.
- [ ] Erros não vazam detalhes internos.

### Testes

- [ ] O comportamento principal foi testado.
- [ ] Casos de erro foram considerados.
- [ ] O build continua funcionando.
- [ ] O lint ou verificação equivalente foi executado.

### Entrega

- [ ] README ou documentação foram atualizados, se necessário.
- [ ] Variáveis de ambiente novas aparecem no `.env.example`.
- [ ] Migrações de banco foram revisadas, se houver.
- [ ] O impacto em produção foi considerado.

---

## Para praticar

Na próxima vez que você revisar (ou pedir revisão de) um pull request, escolha um comentário que você escreveria de forma vaga ("isso tá estranho") e reescreva especificando: o que está estranho, por que é um problema, e uma sugestão concreta de mudança. Se não tiver ninguém para revisar seu código agora, faça esse exercício revisando seu próprio código depois de um dia de distância — você vai notar coisas que não viu na hora de escrever.

---

## Ver também / próxima aula

[piramide-de-testes.md](piramide-de-testes.md) (próxima aula) — code review é uma camada de verificação humana; a pirâmide de testes organiza a camada automatizada que sustenta esse review. Ver também: [checklist-qualidade.md](checklist-qualidade.md), [shift-left.md](shift-left.md).
