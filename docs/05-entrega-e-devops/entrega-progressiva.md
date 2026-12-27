# Entrega Progressiva

## Por que isso importa

Publicar uma versão nova para 100% dos usuários de uma vez é como acender a luz de um teatro inteiro sem saber se o interruptor funciona — se algo der errado, todo mundo sente o problema ao mesmo tempo. Entrega progressiva é a alternativa: liberar a mudança para uma fatia pequena de usuários primeiro, observar se está tudo bem, e só então continuar liberando para o resto. Se algo der errado, o impacto fica contido numa fração pequena de pessoas, não em todo mundo.

## O que é, na prática

Entrega progressiva é um conjunto de técnicas para publicar uma mudança de forma gradual e controlada, em vez de tudo de uma vez. A ideia comum a todas elas: você consegue testar o efeito real da mudança, com tráfego real, antes de comprometer 100% do sistema.

```txt
feature flag: liga/desliga funcionalidade sem precisar de novo deploy
canary release: a versão nova recebe só uma fatia pequena do tráfego primeiro
blue-green: dois ambientes idênticos existem ao mesmo tempo; trocar o
  tráfego de um para o outro é instantâneo
rolling update: substitui as instâncias antigas pelas novas, uma
  (ou um grupo) por vez
dark launch: a funcionalidade já está ativa em produção, mas
  invisível para o usuário — útil para testar performance e
  comportamento antes de mostrar para alguém
```

---

## Exemplo

Imagine uma mudança no algoritmo de cálculo de frete de um e-commerce. Sem entrega progressiva:

```txt
1. deploy publicado
2. 100% dos usuários já estão usando o novo cálculo
3. se o cálculo tiver um bug, todo pedido feito a partir de agora é afetado
```

Com canary release:

```txt
1. deploy publicado, mas só 5% do tráfego usa a versão nova
2. observa-se: a taxa de erro subiu? o tempo de resposta piorou?
   o valor do frete calculado está dentro do esperado?
3. se estiver tudo certo, aumenta gradualmente: 5% → 25% → 100%
4. se algo der errado em qualquer etapa, volta para 0% — e só 5%
   (ou menos) dos pedidos foram afetados, não todos
```

A diferença não é "ser mais lento para publicar" — é descobrir um problema afetando 5% dos usuários, em vez de descobrir o mesmo problema afetando 100%.

---

## Quando usar o quê

- **feature flag**: mudanças de comportamento que precisam poder ser ligadas ou desligadas rápido, sem depender de rodar o pipeline de deploy de novo;
- **canary**: mudanças de infraestrutura ou de runtime, onde vale validar com tráfego real antes de liberar para todo mundo;
- **blue-green**: quando rollback instantâneo é prioridade, e manter dois ambientes completos ao mesmo tempo é viável;
- **rolling update**: padrão em orquestradores como Kubernetes, para trocar instâncias sem downtime perceptível.

---

## Critério para avançar a liberação

```txt
a taxa de erro não subiu
o tempo de resposta não degradou
métricas de negócio (conversão, etc.) não pioraram
nenhum alerta crítico disparou
```

Se qualquer um desses critérios falhar, a expansão para mais usuários deve travar ou reverter automaticamente — não esperar que alguém perceba manualmente olhando um painel.

---

## Erros comuns de quem está aprendendo

```txt
tratar feature flag como solução permanente — flags que ficam
  ativas "para sempre" acumulam complexidade e código morto
  (caminhos antigos que ninguém mais usa, mas continuam no código);
avançar o rollout só "porque parece que está tudo bem", sem um
  critério objetivo (métrica) — sensação não é dado;
usar canary, mas não observar nada de fato durante a fatia
  pequena — se ninguém olha as métricas nesse período, o canary
  não está protegendo de nada;
confundir entrega progressiva com substituto de teste antes do
  deploy — ela reduz o impacto de um problema, não evita que ele
  exista.
```

---

## Checklist

- [ ] Mudanças de comportamento relevantes podem ser desligadas sem novo deploy?
- [ ] Existe critério objetivo (métrica) para expandir um rollout, não só "parece que está ok"?
- [ ] Rollback é mais rápido que esperar o próximo deploy corrigir?
- [ ] Feature flags antigas são removidas depois que a funcionalidade estabiliza?

---

## Para praticar

Pense na última mudança relevante que você publicou (ou uma que você queira publicar em breve). Responda:

1. Se essa mudança fosse liberada só para 5% dos usuários primeiro, o que você observaria para decidir se está segura para os outros 95%?
2. Existe algum jeito simples de desligar essa mudança rapidamente, sem precisar de um novo deploy?

---

## Ver também / próxima aula

[metricas-dora.md](metricas-dora.md) (próxima aula) — como medir, com dados, se o processo de entrega (incluindo entregas progressivas) está realmente funcionando bem. Ver também: [deploy-rollback.md](deploy-rollback.md).
