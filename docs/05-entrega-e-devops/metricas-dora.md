# Métricas DORA

## Por que isso importa

"Nosso time entrega rápido" e "nosso time entrega devagar" são opiniões — e opiniões divergem dependendo de quem você pergunta. As métricas DORA existem para substituir essa discussão por números: tempo real entre escrever código e ele estar em produção, frequência real de deploy, taxa real de deploys que causam problema. É o jeito mais usado hoje para saber, com dados e não com impressão, se o processo de entrega de um time está bom ou ruim — e se está melhorando ou piorando com o tempo.

## O que é, na prática

DORA (DevOps Research and Assessment) é um conjunto de pesquisas que identificou quatro métricas que se correlacionam fortemente com times de alta performance em entrega de software. Não são métricas de "quanto código foi escrito" — são métricas de quão rápido e quão seguro é o processo de levar uma mudança até o usuário.

---

## As 4 métricas

```txt
Lead time for changes: tempo entre o commit e ele estar rodando em produção.
Deployment frequency: com que frequência o time publica em produção.
Change failure rate: % de deploys que causam incidente/rollback.
Time to restore service (MTTR): tempo para recuperar de um incidente.
```

As primeiras duas medem velocidade. As últimas duas medem estabilidade. Um time rápido mas instável (deploys frequentes que quebram tudo) não é um time de alta performance — e um time estável mas extremamente lento (raramente quebra, mas também raramente entrega) também não é.

---

## Referência de patamares

```txt
Elite:  lead time < 1 hora     | deploy várias vezes ao dia | falha < 5%   | MTTR < 1 hora
Alto:   lead time 1 dia-1 sem. | deploy 1x/semana-1x/mês    | falha 5-10%  | MTTR < 1 dia
Médio:  lead time 1 sem.-1 mês | deploy 1x/mês-1x/6 meses   | falha 10-15% | MTTR < 1 semana
Baixo:  lead time > 1 mês      | deploy < 1x/6 meses        | falha > 15%  | MTTR > 1 semana
```

Esses números são referência (Google DORA / State of DevOps), não meta a perseguir cegamente — o objetivo é melhorar a tendência do seu próprio time ao longo do tempo, não bater um número específico só para bater.

---

## Como começar a medir

- **lead time**: o timestamp do commit mais o timestamp do deploy já dá para calcular essa métrica;
- **deployment frequency**: basta contar quantos deploys de produção aconteceram num período;
- **change failure rate**: contar quantos deploys, dentre os realizados, geraram rollback, hotfix ou incidente;
- **MTTR**: timestamp de início do incidente até a confirmação de que ele foi resolvido.

Nenhuma dessas medições exige ferramenta sofisticada para começar — uma planilha simples, alimentada com disciplina, já dá um primeiro retrato real.

---

## Erros comuns de quem está aprendendo

```txt
medir só lead time ou só deployment frequency, ignorando as
  métricas de estabilidade — um time pode parecer "rápido" só
  porque está publicando bugs rápido também;
tratar os patamares (Elite, Alto, Médio, Baixo) como meta
  obrigatória, em vez de referência — perseguir o número sem
  contexto pode incentivar atalho perigoso (pular revisão para
  "deployar mais rápido", por exemplo);
calcular as métricas uma única vez e nunca revisitar — o valor
  está em acompanhar a tendência, não numa foto isolada;
confundir change failure rate com "quantidade de bugs encontrados
  em produção" — a métrica é sobre deploys que causaram
  rollback/incidente, não sobre qualquer bug.
```

---

## Checklist

- [ ] É possível saber quando um commit específico chegou em produção?
- [ ] Deploys de produção são registrados automaticamente?
- [ ] Incidentes/rollbacks causados por deploy são registrados como tal?
- [ ] As 4 métricas são revisadas periodicamente pelo time, não só calculadas uma vez?

---

## Para praticar

Escolha os últimos 5 deploys de um projeto seu (ou simule, se ainda não tiver histórico suficiente) e, para cada um, anote: quando o código foi commitado, quando foi publicado, e se causou algum problema. Com isso, calcule à mão seu lead time médio e sua change failure rate desse período — mesmo uma amostra pequena já mostra se há algo a melhorar.

---

## Ver também / próxima aula

[entrega-progressiva.md](entrega-progressiva.md), [deploy-rollback.md](deploy-rollback.md) — práticas que ajudam diretamente a melhorar change failure rate e MTTR.
