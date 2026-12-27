# Shift Left

## Por que isso importa

Pense em dois jeitos de descobrir que uma função tem um erro de tipo (passar um texto onde devia ser um número). No primeiro, o editor sublinha o erro enquanto você ainda está digitando — você corrige em segundos, sem nem terminar de escrever a função. No segundo, ninguém percebe nada até o código ir para produção, o erro acontecer com um usuário real, alguém abrir um chamado, e você precisar investigar logs para entender o que houve. O bug é o mesmo. O custo de corrigir é completamente diferente.

Shift left é mover verificação (qualidade, segurança, teste) para o mais perto possível do momento em que o código é escrito — em vez de descobrir o problema só no pré-deploy ou em produção. O nome vem de desenhar o ciclo de vida do software como uma linha do tempo da esquerda para a direita: "shift left" empurra a checagem para a esquerda dessa linha, para o começo.

---

## O que é, na prática

```txt
Quanto mais tarde um problema é encontrado, mais caro é corrigi-lo.
Um erro de tipo pego no editor custa segundos.
O mesmo erro pego em produção custa incidente, rollback e investigação.
```

Shift left não é uma ferramenta nova para instalar — é uma forma de organizar as verificações que já existem (lint, teste, revisão, segurança) para que elas rodem o mais cedo possível, em vez de só no final.

---

## Exemplo

Ruim — a única verificação de segurança acontece numa auditoria, meses depois do endpoint já estar em produção, atendendo usuários reais:

```txt
Janeiro:  endpoint /pedidos/:id é criado e publicado.
Junho:    auditoria de segurança encontra que qualquer usuário
          logado pode ver o pedido de qualquer outro ID.
```

Entre janeiro e junho, o problema esteve exposto em produção. Corrigir agora significa também avaliar se algum dado já foi exposto indevidamente.

Melhor — a mesma verificação acontece no desenho do endpoint, antes do código ir para produção:

```txt
Janeiro: ao desenhar o endpoint /pedidos/:id, a pessoa already
         pergunta "o que impede alguém de ver o pedido de outra
         pessoa?" (ver secure-by-design.md) — e implementa a
         verificação de permissão desde o início.
```

A diferença não é a verificação em si — é o momento em que ela acontece. A mesma pergunta, feita seis meses antes, custa minutos. Feita depois, custa um incidente de segurança.

---

## Onde aplicar

```txt
no editor:     lint e typecheck em tempo real, não só no CI.
no commit:     hook de pre-commit roda lint/format antes de permitir commit.
no PR:         CI roda build, lint, typecheck, testes e scan de segurança
               automaticamente — ver ci-cd.md.
no code review: revisão humana acontece no PR, não depois do merge
               — ver code-review.md.
na auditoria de segurança: checklist-appsec.md é consultado durante o
               desenho do endpoint, não só na auditoria de produção.
```

---

## Diferença em relação ao checklist de pré-deploy

[checklist-pre-deploy.md](../05-entrega-e-devops/checklist-pre-deploy.md) é a última barreira antes de publicar — uma rede de segurança final. Shift left é sobre não depender dessa última barreira para encontrar o primeiro problema: se o checklist de pré-deploy é a primeira vez que lint, teste ou revisão de segurança rodam, o shift left não está sendo praticado, mesmo que o checklist exista.

---

## Prática mínima por nível

```txt
Nível 1 (landing page): lint/typecheck no editor já é suficiente.
Nível 2 (sistema com usuários): CI obrigatório em todo PR (lint+test+build).
Nível 3 (sistema crítico): CI obrigatório + scan de segurança/dependências
  no PR (ver supply-chain-security.md) + revisão de segurança no desenho
  do endpoint, não só na auditoria.
```

Ver [02-niveis-de-rigor-por-projeto.md](../00-fundamentos/02-niveis-de-rigor-por-projeto.md) para a classificação completa.

---

## Erros comuns de quem está aprendendo

```txt
ignorar o aviso do lint/typecheck no editor e só prestar atenção
  quando o CI bloqueia o PR — perde a verificação mais barata, que
  já estava disponível antes de terminar de escrever o código;
pensar em segurança só na revisão final do projeto, quando já é
  mais caro mudar a estrutura da funcionalidade;
tratar o checklist de pré-deploy como a primeira verificação, em
  vez de uma confirmação final do que já devia ter sido checado
  antes;
desabilitar ou ignorar um hook de pre-commit "porque está demorando"
  — isso devolve ao CI (ou a produção) um problema que poderia ter
  sido pego em segundos, localmente.
```

---

## Checklist

- [ ] Lint/typecheck rodam no editor ou em hook local, não só no CI?
- [ ] CI bloqueia merge se lint, build ou teste falhar?
- [ ] Revisão de segurança acontece no desenho do endpoint, não só antes do deploy?
- [ ] Code review acontece no PR, antes do merge?
- [ ] O checklist de pré-deploy normalmente passa de primeira (sinal de que os problemas já foram pegos antes)?

---

## Para praticar

Escolha um problema que você só descobriu tarde em algum projeto seu (um bug em produção, um erro de lint ignorado, uma falha de segurança encontrada depois do deploy). Pergunte: em que ponto, mais à esquerda na linha do tempo, esse problema poderia ter sido pego? No editor? No commit? No PR? Anote qual verificação faltava nesse ponto, e se possível, configure-a agora (lint no editor, hook de pre-commit, ou CI no PR) para que o próximo problema do mesmo tipo seja pego mais cedo.

---

## Ver também / próxima aula

[testabilidade.md](testabilidade.md) (próxima aula) — shift left depende de testes rápidos o suficiente para rodar a cada mudança; testabilidade é o que torna isso possível. Ver também: [ci-cd.md](../05-entrega-e-devops/ci-cd.md), [code-review.md](code-review.md), [tdd.md](tdd.md), [checklist-appsec.md](../02-seguranca-appsec/checklist-appsec.md).
