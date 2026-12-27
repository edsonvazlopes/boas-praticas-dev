# ADR - Registro de Decisões Arquiteturais

## Por que isso importa

Seis meses depois, alguém (talvez você mesmo) vai olhar para uma escolha estranha no projeto — "por que esse sistema usa MongoDB em vez do Postgres que a equipe já conhece?" — e não vai ter como saber se foi uma decisão pensada ou um acidente. Sem registro, a única forma de descobrir é perguntar para quem decidiu, se essa pessoa ainda estiver no projeto e ainda lembrar. Na maioria das vezes, ninguém lembra, e a decisão acaba sendo questionada (ou revertida) sem que o motivo original seja levado em conta.

Um ADR existe para resolver exatamente esse problema: registrar, no momento da decisão, o que foi decidido e por quê.

---

## O que é, na prática

ADR significa **Architecture Decision Record** — Registro de Decisão Arquitetural. É um documento curto (cabe em uma página) que guarda três coisas:

- **o contexto** — qual problema ou situação levou a essa decisão precisar ser tomada;
- **a decisão** — o que foi escolhido;
- **as consequências** — o que essa escolha traz de bom e de ruim, incluindo o que ficou mais difícil depois dela.

Não é documentação de como o sistema funciona (isso é outro tipo de documentação). É documentação de **por que** o sistema foi construído de um jeito e não de outro.

---

## Quando criar um ADR

Nem toda decisão merece um ADR — só as que são caras de reverter depois ou que vão gerar a mesma pergunta repetidamente:

- escolha de banco de dados;
- escolha de framework;
- mudança de arquitetura;
- adoção de fila, cache ou serviço externo;
- decisão de deploy;
- estratégia de autenticação;
- escolha de padrão de organização do projeto.

Se a decisão é fácil de desfazer e não vai gerar dúvida futura (por exemplo, o nome de uma variável), não precisa de ADR.

---

## Exemplo

Ruim — a decisão existe só na cabeça de quem decidiu, sem nenhum rastro:

```txt
(Em uma conversa de chat, sem registro)
"Vamos usar Redis para a fila de e-mails."
```

Seis meses depois, alguém pergunta "por que Redis e não só uma tabela no banco?" e ninguém tem resposta — só o resultado da decisão, sem o raciocínio.

Melhor — a mesma decisão, registrada como ADR:

```txt
Título: Uso de Redis para fila de envio de e-mails
Status: Aceito
Contexto: o envio de e-mails transacionais (confirmação de cadastro,
  recuperação de senha) estava sendo feito de forma síncrona dentro
  da requisição HTTP, deixando a resposta lenta e sujeita a falha
  se o provedor de e-mail estivesse fora do ar.
Decisão: mover o envio para uma fila assíncrona usando Redis (via
  biblioteca X), processada por um worker separado.
Consequências:
  + requisição HTTP fica rápida, não depende do provedor de e-mail
  + falha no envio não derruba o cadastro do usuário
  - precisa de mais uma peça de infraestrutura para manter (Redis)
  - mensagens em caso de falha do worker precisam de tratamento
    (retry, dead-letter) que não existia antes
Alternativas consideradas: tabela de "jobs pendentes" no próprio
  banco, processada por um cron — descartada por falta de suporte
  nativo a retry/visibilidade que o Redis já oferece.
Data: 2026-03-10
Responsável: equipe de backend
```

Quem ler esse documento daqui a um ano entende não só o que foi decidido, mas também o que foi considerado e descartado.

---

## Estrutura recomendada

```txt
Título
Status
Contexto
Decisão
Consequências
Alternativas consideradas
Data
Responsável
```

Status costuma ser algo como "proposto", "aceito", "substituído por outro ADR" — registrar isso evita que alguém siga uma decisão que já foi revista.

---

## Erros comuns de quem está aprendendo

```txt
escrever o ADR depois, de memória, semanas após a decisão ter sido
  tomada — o contexto já não está fresco e detalhes se perdem;
registrar só a decisão, sem o contexto — sem saber qual problema
  motivou a escolha, fica impossível avaliar se ela ainda faz sentido
  quando o cenário mudar;
não registrar as alternativas descartadas — sem isso, alguém no
  futuro propõe de novo a mesma alternativa, sem saber que ela já
  foi avaliada e rejeitada por um motivo específico;
criar ADR para toda decisão pequena, o que faz a prática ser
  abandonada por excesso de burocracia.
```

---

## Checklist

- [ ] A decisão afeta o futuro do projeto?
- [ ] O contexto foi explicado?
- [ ] A decisão foi registrada?
- [ ] Consequências positivas e negativas foram anotadas?
- [ ] Alternativas foram consideradas?

---

## Para praticar

Pense em uma decisão técnica que você (ou sua equipe) já tomou no projeto atual sem documentar — pode ser a escolha de uma biblioteca, um padrão de pastas, ou a forma de lidar com autenticação.

1. Escreva um ADR curto para essa decisão, usando a estrutura acima.
2. No campo "Alternativas consideradas", anote pelo menos uma opção que foi descartada e por quê.
3. Guarde esse ADR em uma pasta `docs/adr/` (ou equivalente) no seu projeto, para servir de referência da próxima vez que alguém questionar essa escolha.

---

## Ver também / próxima aula

[arquitetura-limpa.md](arquitetura-limpa.md) (próxima aula) — um dos tipos de decisão mais comuns para registrar em ADR é justamente a escolha de estilo arquitetural. Ver também: [checklist-arquitetura.md](checklist-arquitetura.md).
