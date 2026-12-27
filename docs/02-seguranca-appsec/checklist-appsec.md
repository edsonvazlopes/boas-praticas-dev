# Checklist AppSec

## Por que isso importa

As aulas anteriores deste pilar explicam, uma a uma, por que cada cuidado de segurança existe — controle de acesso, validação de entrada, gestão de segredos, dependências. Este arquivo é diferente: é a lista de verificação prática para aplicar tudo isso de uma vez, num projeto real, antes de considerar uma funcionalidade ou um deploy "pronto". Use-o como última checagem, não como primeira leitura sobre o assunto.

## Como usar este checklist

Use em projetos com login, formulários, banco de dados, integrações ou dados pessoais. Percorra cada seção marcando o que já está garantido — qualquer item não marcado é um risco conhecido que vale corrigir antes de ir para produção, não depois.

---

## Segredos

- [ ] `.env` não está versionado.
- [ ] `.env.example` existe.
- [ ] Chaves foram rotacionadas quando expostas.
- [ ] Tokens têm permissões mínimas.

---

## Entrada e saída

- [ ] Entradas são validadas no servidor.
- [ ] Saídas são escapadas quando necessário.
- [ ] Uploads são controlados.
- [ ] Tamanho de payload é limitado.

---

## Acesso

- [ ] Autenticação foi implementada corretamente.
- [ ] Autorização é verificada no servidor.
- [ ] Rotas privadas não são indexáveis.
- [ ] Usuários não acessam dados de outros usuários.

---

## Operação

- [ ] Logs não vazam dados sensíveis.
- [ ] Erros não mostram stack trace em produção.
- [ ] Dependências foram verificadas.
- [ ] HTTPS está ativo.
- [ ] Headers de segurança foram considerados.

Ver também: [gestao-de-segredos.md](gestao-de-segredos.md) e [supply-chain-security.md](supply-chain-security.md) para um nível mais maduro de segredos e dependências.

---

## Para praticar

Aplique este checklist agora no seu próprio projeto, seção por seção. Para cada item não marcado, registre como uma pendência concreta (não precisa resolver tudo na hora) e priorize pelos itens de "Acesso" e "Segredos" primeiro — são os que custam mais caro quando ignorados.

---

## Ver também / próxima aula

[owasp-basico.md](owasp-basico.md) (próxima aula) — depois do checklist prático, entenda a referência por trás dele: as categorias de risco mais comuns segundo a OWASP. Ver também: [secure-by-design.md](secure-by-design.md), [privacidade-lgpd.md](privacidade-lgpd.md).
