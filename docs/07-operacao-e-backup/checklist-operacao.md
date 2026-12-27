# Checklist de Operação

## Por que isso importa

Publicar o sistema não é o fim do trabalho — é o início de uma fase diferente, onde o que importa não é mais "o código está pronto?" e sim "o sistema continua de pé, e eu saberia se ele parasse?". Muitos projetos têm cuidado no desenvolvimento e nenhum cuidado depois: ninguém olha os logs, ninguém sabe se o backup está rodando de fato, ninguém percebe que uma dependência está desatualizada há meses. Esse checklist existe para a fase de operação ter o mesmo nível de atenção que a fase de construção.

## Como usar este checklist

Use depois da publicação, e revisite periodicamente durante a manutenção — não é algo que se confere uma vez só e se esquece. Boa parte dos itens abaixo só tem valor se forem revisitados com regularidade (ex.: "dependências são atualizadas periodicamente" não se resolve marcando a caixa uma vez).

---

## Monitoramento

- [ ] O sistema possui logs acessíveis.
- [ ] Erros em produção são monitorados.
- [ ] Há forma de medir disponibilidade.
- [ ] Há forma de medir uso.

---

## Infraestrutura

- [ ] DNS está documentado.
- [ ] HTTPS está válido.
- [ ] Custos e limites do serviço são conhecidos.
- [ ] Backups existem quando há dados.

---

## Manutenção

- [ ] Dependências são atualizadas periodicamente.
- [ ] Pendências são registradas.
- [ ] Incidentes são documentados.
- [ ] Há plano de rollback ou restauração.

---

## Para praticar

Aplique este checklist agora no seu próprio projeto, mesmo que ele já esteja em produção há tempo. Para cada item marcado como "não" ou "não sei", isso é um achado real — registre como prioridade, porque normalmente é exatamente esse tipo de lacuna que vira incidente mais tarde.

---

## Ver também / próxima aula

[health-check.md](health-check.md) (próxima aula) — um dos mecanismos mais simples para sustentar o item de "monitoramento" deste checklist. Ver também: [infraestrutura-como-codigo.md](infraestrutura-como-codigo.md).
