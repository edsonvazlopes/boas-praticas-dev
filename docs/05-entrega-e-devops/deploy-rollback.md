# Deploy e Rollback

## Por que isso importa

Todo deploy carrega um risco, mesmo passando por testes e checklist: o ambiente de produção tem dados reais, tráfego real e combinações de uso que nem sempre aparecem em desenvolvimento. Quando algo dá errado depois de publicar, a pergunta que decide o tamanho do problema não é "por que quebrou?" — é "quanto tempo leva para voltar ao normal?". Rollback é a resposta para essa segunda pergunta, e ela precisa estar pronta *antes* do deploy, não inventada às pressas no meio do incidente.

## O que é, na prática

**Deploy** é o processo de publicar uma versão nova do sistema, tornando-a acessível para os usuários. **Rollback** é o caminho de volta: desfazer essa publicação e voltar para a versão anterior, que estava funcionando.

A diferença entre uma equipe tranquila e uma equipe em pânico, quando um deploy dá problema, quase nunca é a gravidade do bug — é se existe um caminho de rollback já testado e rápido, ou se alguém vai ter que descobrir na hora como desfazer a mudança.

---

## Exemplo

Imagine que você publicou uma nova versão e, vinte minutos depois, a taxa de erro do sistema sobe.

Sem plano de rollback, o que acontece costuma ser:

```txt
1. alguém percebe o problema (às vezes só quando o usuário reclama)
2. tenta entender o que mudou
3. tenta corrigir o bug em produção, sob pressão
4. escreve a correção, testa às pressas, publica de novo
5. espera e reza
```

Cada um desses passos, feito sob pressão, é uma chance de criar um segundo problema em cima do primeiro.

Com plano de rollback:

```txt
1. alguém percebe o problema
2. confirma que é o deploy mais recente (compara com a versão anterior)
3. reverte para a versão anterior — processo já conhecido e rápido
4. sistema volta a funcionar
5. investiga a causa com calma, sem pressão de produção fora do ar
```

O bug ainda existe e precisa ser corrigido — mas isso acontece depois, sem o sistema quebrado enquanto isso.

---

## Antes do deploy

- executar build;
- executar testes;
- conferir variáveis de ambiente;
- revisar migrações de banco;
- verificar domínio e HTTPS;
- registrar a versão publicada (para saber exatamente o que reverter, se precisar);
- preparar o caminho de rollback antes — não depois que o problema aparecer.

---

## Estratégias de rollback

```txt
voltar para o commit anterior
restaurar o build anterior
reverter uma migração de banco, quando for seguro fazer isso
desativar uma feature flag
restaurar um backup
```

Qual estratégia usar depende do que mudou. Uma mudança só de código costuma reverter rápido (voltar ao build anterior). Uma mudança de banco de dados é mais delicada — reverter uma migração nem sempre é seguro se dados novos já foram gravados.

---

## Erros comuns de quem está aprendendo

```txt
só pensar em rollback depois que o problema já aconteceu — nesse
  momento, sob pressão, é fácil cometer um segundo erro;
achar que "reverter o código" sempre resolve, sem considerar que
  uma migração de banco já aplicada pode não ter volta simples;
não registrar qual versão estava em produção antes do deploy —
  sem essa informação, não dá para saber com certeza o que reverter;
testar o processo de rollback só na teoria, nunca na prática —
  o primeiro incidente real não é o melhor momento para descobrir
  que o rollback não funciona como esperado.
```

---

## Checklist

- [ ] Existe versão identificável?
- [ ] Existe backup quando há dados?
- [ ] O deploy é reproduzível?
- [ ] Existe caminho de rollback?
- [ ] A equipe sabe como reverter?
- [ ] Logs podem ser consultados após publicação?

---

## Para praticar

No seu projeto atual, escreva (mesmo que em poucas linhas, num arquivo ou anotação) a resposta para: "se a próxima versão publicada quebrar algo em produção, quais são os passos exatos para voltar à versão anterior?". Se você não souber responder com confiança, esse é o ponto a resolver antes do próximo deploy — não depois.

---

## Ver também / próxima aula

[entrega-progressiva.md](entrega-progressiva.md) (próxima aula) — estratégias (canary, blue-green, feature flag) que reduzem o impacto de um deploy problemático antes mesmo de precisar de rollback completo. Ver também: [metricas-dora.md](metricas-dora.md).
