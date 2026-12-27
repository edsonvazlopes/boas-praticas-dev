# Checklist de Qualidade

## Por que isso importa

É muito fácil, na pressa de entregar, esquecer algo simples: testar o formulário em uma tela de celular, atualizar o `.env.example` com uma variável nova, ou checar se uma mensagem de erro realmente ajuda quem vai ler. Nenhum desses itens, sozinho, parece grave — mas são exatamente esses detalhes esquecidos que geram retrabalho, bugs em produção e aquele "ah, esqueci de avisar sobre isso" depois do deploy.

Este checklist existe para reduzir a dependência da memória. Em vez de confiar que você vai lembrar de tudo, você confere uma lista objetiva antes de considerar qualquer entrega pronta.

## Como usar este checklist

Antes de marcar uma tarefa como concluída (ou abrir um pull request), percorra as seções abaixo. Não é necessário que toda seção se aplique a toda entrega — uma correção pequena de bug pode não tocar em "Manutenção", por exemplo. Mas vale revisar a lista inteira, mesmo que rápido, em vez de pular direto para o que parece óbvio.

---

## Build e verificação

- [ ] Build executa sem erro.
- [ ] Lint executa sem erro crítico.
- [ ] Tipagem executa sem erro, quando aplicável.
- [ ] Dependências estão instaladas e documentadas.

---

## Testes

- [ ] Regras importantes foram testadas.
- [ ] Fluxos principais foram testados manualmente ou por E2E.
- [ ] Formulários foram testados.
- [ ] Erros esperados foram testados.

---

## Experiência

- [ ] Layout foi testado em celular.
- [ ] Estados de loading foram considerados.
- [ ] Mensagens de erro são claras.
- [ ] Links principais funcionam.

---

## Manutenção

- [ ] README foi atualizado.
- [ ] `.env.example` foi atualizado.
- [ ] Deploy foi documentado.
- [ ] Pendências conhecidas foram registradas.

---

## Para praticar

Aplique este checklist agora, na entrega mais recente do seu projeto (mesmo que já tenha sido publicada). Marque item por item, honestamente. Qualquer item que você não conseguir marcar com confiança é uma lacuna real — e vale mais corrigir agora do que descobrir em produção.

---

## Ver também / próxima aula

[code-review.md](code-review.md) (próxima aula) — depois de revisar sua própria entrega com este checklist, o code review aplica uma segunda camada de revisão, feita por outra pessoa. Ver também: [piramide-de-testes.md](piramide-de-testes.md), [shift-left.md](shift-left.md).
