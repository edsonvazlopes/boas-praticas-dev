# Gestão de Segredos

## Por que isso importa

É comum um segredo (chave de API, senha de banco, token de serviço) acabar exposto sem ninguém ter "feito nada de errado" de forma óbvia: alguém comita um `.env` por engano, alguém cola uma chave numa mensagem do Slack para "testar rápido", alguém deixa uma credencial de produção num repositório que era para ser privado e não era. A partir do momento em que um segredo aparece em texto puro em qualquer lugar fora do seu cofre — git, chat, e-mail — ele precisa ser tratado como comprometido, porque não tem como saber quem mais viu.

Manter `.env` fora do Git é o mínimo. Em qualquer sistema com mais de um ambiente, mais de uma pessoa no time, ou alguma exigência de compliance, segredos precisam de um ciclo de vida gerenciado — não só "um arquivo que ninguém commita".

---

## Problemas do `.env` puro

```txt
segredo de longa duração, raramente rotacionado
acesso ao segredo = acesso ao arquivo, sem trilha de quem usou
revogação exige redeploy manual em todo lugar que usa o valor
```

Um arquivo `.env` resolve o problema de "não deixar a chave no código-fonte". Mas não resolve "quem acessou essa chave e quando", nem "como troco essa chave sem precisar atualizar manualmente cinco lugares diferentes".

---

## Prática mais madura

```txt
cofre de segredos (Vault, AWS Secrets Manager, Cloudflare Secrets Store, Doppler...)
segredos de curta duração quando o provedor suporta (credenciais que expiram em horas)
rotação automática programada, não só "quando vaza"
acesso por identidade (IAM/serviço), não por arquivo compartilhado
trilha de auditoria: quem/o que acessou qual segredo e quando
```

Para um projeto pessoal ou um MVP pequeno, `.env` fora do Git ainda é aceitável como ponto de partida. Mas isso é o piso, não o destino — à medida que o projeto cresce, o ideal é migrar para um cofre dedicado.

---

## Hierarquia de risco

Nem todo segredo tem o mesmo peso se exposto. Vale classificar:

```txt
Baixo:  chave de API de serviço não crítico, sem custo se exposta.
Médio:  credencial de banco de dados, chave de serviço de e-mail.
Alto:   chave de assinatura, credencial de produção com escrita,
        chave que dá acesso a dados pessoais ou financeiros.
```

Segredos de risco alto merecem cofre dedicado e rotação ativa — não é razoável tratá-los com o mesmo descuido de uma chave de teste sem custo.

---

## Exemplo

Ruim — a chave de produção vive só num `.env` local, sem rotação, e foi compartilhada uma vez por mensagem para "resolver rápido":

```txt
# .env (nunca commitado, mas também nunca rotacionado em 2 anos)
STRIPE_SECRET_KEY=sk_live_xxxxxxxxxxxx
```

Se essa chave aparecer um dia num print de tela, numa mensagem ou num log por engano, não tem como saber por quanto tempo ficou exposta nem quem teve acesso — porque nunca houve trilha nem rotação.

Melhor — a chave fica num cofre de segredos, com escopo mínimo e rotação programada, e o time tem o hábito de tratar qualquer exposição como incidente:

```txt
Chave de produção --> Secrets Manager (acesso por IAM, não por arquivo)
Rotação automática a cada N dias
Se exposta: revogar imediatamente, gerar nova, registrar o incidente
```

A diferença não é só "onde a chave fica guardada" — é existir um plano para quando (não se) algo vazar.

---

## Erros comuns de quem está aprendendo

```txt
commitar o .env "só uma vez, por engano" — uma vez no histórico do Git
  é o suficiente para considerar a chave exposta, mesmo removendo depois;
compartilhar segredo de produção por chat ou e-mail "para resolver rápido"
  em vez de usar o cofre que o time já tem;
usar a mesma chave em desenvolvimento, staging e produção — um vazamento
  no ambiente de teste compromete produção também;
nunca rotacionar uma chave "porque está funcionando" — chave antiga
  e nunca trocada é mais valiosa para quem a obtém de forma indevida;
achar que remover o arquivo do repositório remove o segredo do
  histórico do Git — não remove, o commit antigo ainda existe.
```

---

## Checklist

- [ ] Segredos de produção não circulam por chat, e-mail ou arquivo compartilhado sem controle.
- [ ] Existe plano de rotação para segredos de risco alto/médio.
- [ ] Ao revogar um segredo, dá para saber tudo que precisa ser atualizado.
- [ ] Segredos diferem entre ambientes (dev ≠ staging ≠ produção).
- [ ] Há registro de quem/o que acessa segredos de produção.

---

## Para praticar

No seu projeto atual:

1. Liste todas as chaves/segredos que o projeto usa (banco, e-mail, pagamento, APIs externas).
2. Para cada uma, classifique o risco (baixo/médio/alto) usando a hierarquia acima.
3. Para as de risco alto, confirme: elas estão só num `.env` local ou já num cofre de segredos? Se só no `.env`, esse é um ponto a evoluir antes de ir para produção.

---

## Ver também / próxima aula

[supply-chain-security.md](supply-chain-security.md) (próxima aula) — segredos também circulam por pipelines de CI/CD; proteger a cadeia de build e dependências é a continuação natural deste cuidado. Ver também: [checklist-appsec.md](checklist-appsec.md), [autenticacao-autorizacao.md](autenticacao-autorizacao.md).
