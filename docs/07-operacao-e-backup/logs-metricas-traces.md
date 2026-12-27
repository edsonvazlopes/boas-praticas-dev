# Logs, Métricas e Traces

## Por que isso importa

Um usuário reporta "o sistema deu erro ao finalizar a compra", sem mais detalhes. Sem nenhum registro do que aconteceu naquele momento, investigar isso é tentar adivinhar — testar cenários na esperança de reproduzir o mesmo erro. Com logs, métricas e traces, a mesma investigação vira uma busca: procurar o que aconteceu naquele horário, para aquele usuário, e ver exatamente onde a falha ocorreu. Observabilidade é isso — ter dados suficientes para entender o que está acontecendo no sistema sem precisar adivinhar.

## O que é, na prática

Observabilidade é a capacidade de entender o estado interno de um sistema observando o que ele produz de fora (logs, métricas, traces), sem precisar parar tudo e investigar manualmente linha por linha. Os três pilares cobrem ângulos diferentes do mesmo problema:

- **logs** registram eventos individuais — "o que aconteceu";
- **métricas** mostram números ao longo do tempo — "como está se comportando";
- **traces** acompanham uma requisição específica através de várias partes do sistema — "por onde ela passou e onde demorou ou falhou".

---

## Logs

Logs registram eventos que acontecem no sistema. Exemplos:

```txt
usuário autenticado
erro ao salvar pedido
falha em integração externa
tentativa de acesso negado
```

Evite registrar senhas, tokens, documentos, dados sensíveis e conteúdo privado nos logs — um log vazado (por configuração errada, acesso indevido, ferramenta de terceiro) não deveria expor informação que comprometa alguém.

---

## Métricas

Métricas mostram números ao longo do tempo, permitindo ver tendência, não só um instante isolado. Exemplos:

```txt
quantidade de acessos
tempo de resposta
taxa de erro
uso de CPU/memória
fila pendente
```

Uma métrica isolada ("taxa de erro agora é 2%") diz pouco. O valor aparece quando você compara com o histórico: "a taxa de erro subiu de 0,5% para 2% depois do último deploy" já é um sinal concreto de investigar.

---

## Traces

Traces ajudam a acompanhar uma requisição passando por vários serviços — essencial em sistemas distribuídos, onde um log isolado, de um serviço só, não mostra o caminho completo de uma falha.

### Exemplo de cenário

Imagine uma compra que passa por três serviços: API principal, serviço de pagamento e serviço de estoque. Sem trace, um erro na compra gera três logs separados, em três sistemas diferentes, sem nada que os conecte — alguém precisa adivinhar que os três pertencem à mesma requisição, comparando horários manualmente.

Com trace, os três logs compartilham o mesmo identificador, e dá para reconstruir a história completa:

```txt
[trace-id: abc123] API principal recebeu o pedido
[trace-id: abc123] serviço de pagamento aprovou
[trace-id: abc123] serviço de estoque falhou: item indisponível
```

### Na prática (OpenTelemetry)

```txt
um trace ID único é gerado na entrada da requisição
esse ID é propagado entre serviços via header (ex.: traceparent)
cada serviço cria spans (etapas) dentro do mesmo trace
logs e métricas referenciam o trace ID, permitindo correlacionar os 3 pilares
```

OpenTelemetry é o padrão vendor-neutral para instrumentar logs, métricas e traces — evita prender a instrumentação a um fornecedor específico (a ferramenta que recebe os dados pode trocar sem reescrever a instrumentação no código).

---

## Erros comuns de quem está aprendendo

```txt
registrar dado sensível no log (senha, token, documento) "para
  facilitar debug" — qualquer vazamento de log vira, nesse caso,
  um incidente de segurança;
ter logs, mas não ter nenhuma métrica — sem métrica, não dá para
  saber se algo está piorando com o tempo, só ver eventos isolados;
em sistema com múltiplos serviços, não propagar nenhum identificador
  de trace entre eles — cada log fica isolado, e juntar a história
  completa de uma falha exige adivinhação manual;
criar logs verbosos demais, sem nenhuma estrutura (texto livre em
  vez de campos estruturados) — dificulta buscar e filtrar depois.
```

---

## Checklist

- [ ] Erros importantes geram logs?
- [ ] Logs não vazam dados sensíveis?
- [ ] Existem métricas mínimas?
- [ ] Tempo de resposta é observável?
- [ ] Falhas externas são rastreáveis?
- [ ] Uma requisição pode ser seguida de ponta a ponta por um trace ID, mesmo passando por mais de um serviço?
- [ ] Logs e traces podem ser correlacionados (mesmo ID em ambos)?

---

## Para praticar

No seu projeto, escolha um endpoint importante e verifique: se ele falhar agora, existe algum log que mostre o que aconteceu? Se a resposta for não, adicione um log de erro nesse ponto. Depois, pense em uma métrica simples (tempo de resposta, por exemplo) que ainda não existe para esse endpoint, e descreva como você a adicionaria.

---

## Ver também / próxima aula

[health-check.md](health-check.md) — observabilidade contínua (este capítulo) e verificação pontual de saúde (health check) se complementam: um mostra tendência e histórico, o outro responde "está vivo agora?".
