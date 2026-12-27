# Privacidade e LGPD

## Por que isso importa

Já aconteceu várias vezes, no Brasil e fora, de uma empresa ser multada não porque foi invadida, mas porque guardava dado pessoal que nunca devia ter coletado, por um tempo maior do que precisava, sem deixar claro para o usuário o que fazia com aquilo. Segurança e privacidade são vizinhas, mas resolvem problemas diferentes: você pode ter um sistema impossível de invadir e, ainda assim, estar errado com a privacidade dos seus usuários — simplesmente por coletar mais dado do que precisa, ou por não dar ao usuário um jeito de saber e controlar o que existe sobre ele.

```txt
Segurança pergunta:   como impedir acesso indevido?
Privacidade pergunta: eu realmente preciso coletar esse dado, por
                       quanto tempo, com qual base legal, e o usuário
                       sabe disso?
```

A LGPD (Lei Geral de Proteção de Dados) é a lei brasileira que regula como dados pessoais podem ser coletados, usados, guardados e descartados. Não é burocracia opcional para projeto pequeno — qualquer sistema que coleta nome, e-mail, CPF, ou até endereço IP de forma identificável já está sujeito a ela.

---

## O que entra nesse pilar

```txt
LGPD
política de privacidade
termos de uso
cookies
analytics
formulários
retenção de dados
exclusão de conta
consentimento
```

Para qualquer site público profissional, esse pilar deve existir desde o início — não é algo para "resolver depois que o produto crescer". Quanto mais tarde se pensa em privacidade, mais dado já foi coletado sem base legal clara, e mais difícil é corrigir retroativamente.

---

## A pergunta que orienta tudo

Antes de adicionar um campo a um formulário, uma integração de analytics, ou qualquer coleta de dado, vale parar e perguntar:

```txt
Eu realmente preciso desse dado para o que o sistema faz?
Por quanto tempo preciso guardá-lo?
Qual é a base legal para coletar esse dado (consentimento, execução
  de contrato, obrigação legal, etc.)?
O usuário sabe que esse dado está sendo coletado e para quê?
```

Se a resposta para "eu realmente preciso" for "não tenho certeza, mas pode ser útil no futuro", isso é um sinal de que o dado provavelmente não deveria ser coletado agora. Esse princípio se chama minimização: colete só o que o sistema precisa para funcionar hoje.

---

## Erros comuns de quem está aprendendo

```txt
coletar dado "porque pode ser útil depois" em vez de coletar só o que
  a funcionalidade atual realmente precisa (viola minimização);
adicionar Google Analytics ou pixel de rastreamento sem avaliar se
  isso exige consentimento do usuário antes de carregar;
não ter política de privacidade porque "o projeto é pequeno" — o
  tamanho do projeto não isenta da lei quando há coleta de dado pessoal;
guardar dado de usuário indefinidamente, sem nunca definir por quanto
  tempo ele precisa ficar armazenado;
tratar privacidade como tarefa só do jurídico — boa parte das decisões
  (o que coletar, por quanto tempo, onde armazenar) é decisão técnica.
```

---

## Checklist

- [ ] O projeto coleta apenas dados necessários (minimização).
- [ ] Há política de privacidade.
- [ ] Há termos de uso quando necessário.
- [ ] Cookies e analytics foram avaliados quanto à necessidade de consentimento.
- [ ] Formulários deixam claro o destino dos dados.
- [ ] Existe política de retenção.
- [ ] Existe caminho para exclusão ou correção de dados quando aplicável.
- [ ] A base legal para cada tratamento de dado está clara.

---

## Para praticar

No seu projeto:

1. Liste todos os formulários e integrações (analytics, pixels, APIs externas) que coletam algum dado de usuário.
2. Para cada um, responda: esse dado é realmente necessário para a funcionalidade? Existe política de retenção definida?
3. Se faltar política de privacidade ou termos de uso, comece pelo checklist de publicação linkado abaixo, que detalha a implementação prática (cookie banner, páginas legais).

---

## Ver também / próxima aula

Itens de implementação (cookie banner, páginas legais, checklist de publicação) ficam detalhados no [checklist de publicação](../06-publicacao-seo-performance/checklist-seo-performance-publicacao.md#19-privacidade-lgpd-e-confiança). Ver também: [checklist-appsec.md](checklist-appsec.md), [secure-by-design.md](secure-by-design.md).
