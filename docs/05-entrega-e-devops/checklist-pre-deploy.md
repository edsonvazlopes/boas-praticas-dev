# Checklist Pré-Deploy

## Por que isso importa

A maioria dos incidentes de "deploy quebrou produção" não vem de um bug raro e imprevisível — vem de algo simples que ficou de fora na pressa: uma variável de ambiente esquecida, um teste que falhou e foi ignorado, uma migração de banco que ninguém revisou. Um checklist existe para que essas coisas não dependam da memória de quem está publicando naquele dia, especialmente quando a publicação é feita correndo, no fim do expediente, ou por alguém que não foi quem implementou a mudança.

## Como usar este checklist

Rode item por item, sempre antes de publicar uma nova versão. Não pule etapas porque "dessa vez é só uma mudança pequena" — é exatamente nas mudanças pequenas que o checklist é esquecido, e é nelas que os incidentes "bobos" acontecem.

---

## Código

- [ ] Build executa sem erro.
- [ ] Lint executa sem erro crítico.
- [ ] Testes importantes passaram.
- [ ] Código foi revisado.

---

## Configuração

- [ ] Variáveis de ambiente estão corretas.
- [ ] `.env.example` está atualizado.
- [ ] Segredos não estão versionados.
- [ ] Configuração de produção foi conferida.

---

## Banco e dados

- [ ] Migrações foram revisadas.
- [ ] Backup foi feito quando necessário.
- [ ] Dados de teste não vão para produção.

---

## Publicação

- [ ] Domínio está correto.
- [ ] HTTPS está ativo.
- [ ] Página 404 existe.
- [ ] Logs podem ser acessados.
- [ ] Rollback foi planejado.

---

## Para praticar

Aplique este checklist agora no seu próprio projeto, antes do próximo deploy real. Marque item por item — se algum não fizer sentido para o seu contexto, registre por quê, em vez de simplesmente ignorá-lo.

---

## Ver também / próxima aula

[deploy-rollback.md](deploy-rollback.md) (próxima aula) — o que fazer quando, mesmo com o checklist, algo dá errado depois do deploy. Ver também: [ci-cd.md](ci-cd.md), [ambientes-env.md](ambientes-env.md).
