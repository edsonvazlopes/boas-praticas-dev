# Pirâmide de Testes

## Por que isso importa

Imagine que seu projeto só tem testes end-to-end: testes que abrem o navegador, simulam um usuário clicando em botões, e verificam a tela final. Eles dão muita confiança — mas são lentos (minutos, não segundos) e, quando falham, é difícil saber exatamente qual parte quebrou, porque o teste passa por muitas camadas do sistema de uma vez. Agora imagine o oposto: só testes unitários, rápidos e precisos, mas que nunca verificam se as peças realmente funcionam juntas quando o usuário usa o sistema de verdade.

A pirâmide de testes existe para equilibrar isso: usar mais do tipo de teste que é rápido e preciso, e menos do tipo que é lento mas dá confiança de ponta a ponta.

---

## O que é, na prática

A pirâmide é uma forma de visualizar a proporção ideal entre os três tipos principais de teste, segundo custo, velocidade e confiança:

```txt
Base: muitos testes unitários.
Meio: alguns testes de integração.
Topo: poucos testes end-to-end.
```

A base é larga porque testes unitários são rápidos de escrever, rápidos de rodar e fáceis de apontar exatamente onde quebrou. O topo é estreito porque testes end-to-end são valiosos, mas caros — cada um demora mais para rodar e para manter, então você usa poucos, guardados para os fluxos mais críticos.

---

## Testes unitários

Testam pequenas partes isoladas, como funções, regras e serviços, sem depender de banco de dados, rede ou outras partes do sistema.

São rápidos (rodam em milissegundos) e ajudam a localizar erro com precisão — se um teste unitário de `calcularDesconto()` falha, você sabe exatamente onde está o problema, sem precisar investigar o resto do sistema.

---

## Testes de integração

Testam a comunicação entre partes, como uma rota de API conversando com o banco de dados real (ou um banco de teste).

São mais lentos que os unitários, mas verificam cenários mais próximos da realidade — por exemplo, se a query realmente salva os dados certos, não só se a função que monta a query está correta isoladamente.

---

## Testes end-to-end

Simulam o uso real do sistema, do início ao fim — um usuário abrindo a tela, preenchendo um formulário, e vendo o resultado.

São úteis para fluxos críticos (cadastro, login, finalização de compra), mas não devem cobrir tudo: são os mais lentos e os mais frágeis (qualquer mudança pequena na tela pode quebrar o teste, mesmo sem bug real).

---

## Erros comuns de quem está aprendendo

```txt
escrever só testes end-to-end porque "parecem mais reais", e
  descobrir depois que a suíte de testes demora 20 minutos para
  rodar e ninguém quer esperar isso a cada mudança;
escrever só testes unitários e nunca verificar se as peças
  realmente funcionam juntas — o sistema "passa todos os testes"
  e ainda assim quebra quando alguém usa de verdade;
testar a mesma regra de negócio nos três níveis (unitário,
  integração e E2E) sem necessidade — isso não aumenta confiança
  na mesma proporção que aumenta o tempo de manutenção dos testes;
inverter a pirâmide sem perceber (mais E2E do que unitário) e só
  notar o problema quando a suíte de testes começa a demorar demais
  para dar feedback.
```

---

## Checklist

- [ ] Regras importantes têm teste unitário?
- [ ] Integrações críticas foram testadas?
- [ ] Fluxos principais têm teste E2E ou checklist manual?
- [ ] Testes são executáveis por comando?
- [ ] Testes não dependem de ordem escondida?

---

## Para praticar

Liste os testes que existem no seu projeto (ou, se não existir nenhum, os que você pretende escrever primeiro). Classifique cada um como unitário, integração ou E2E. Olhe a proporção: está parecida com a pirâmide (muitos unitários, poucos E2E), ou está invertida? Se estiver invertida, escolha um teste E2E que verifica uma regra de negócio isolada e reescreva como teste unitário — deve ficar mais rápido e mais fácil de manter.

---

## Ver também / próxima aula

[testes-unitarios-integracao-e2e.md](testes-unitarios-integracao-e2e.md) (próxima aula) — aprofunda a diferença prática entre os três tipos, com exemplos de quando usar cada um. Ver também: [testes-contrato-resiliencia.md](testes-contrato-resiliencia.md), [testabilidade.md](testabilidade.md).
