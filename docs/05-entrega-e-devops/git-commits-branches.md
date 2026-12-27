# Git, Commits e Branches

## Por que isso importa

Imagine precisar entender por que uma linha de código mudou há três meses, e o commit que a alterou se chama "ajustes". Ou precisar desfazer só uma parte de uma mudança, mas ela está misturada com dez outras coisas no mesmo commit. O histórico do Git é, na prática, a documentação de "o que mudou e por quê" — quando os commits são confusos ou genéricos demais, essa documentação simplesmente não existe, mesmo que o histórico tecnicamente esteja lá.

## O que é, na prática

Git é a ferramenta que guarda o histórico de mudanças do código. Cada commit é um "ponto de salvamento" com uma mensagem explicando o que mudou. Branches são linhas paralelas de desenvolvimento — permitem trabalhar numa funcionalidade nova sem afetar o código que já está estável.

Um commit bem feito tem duas qualidades: é pequeno o suficiente para tratar de um assunto só, e tem uma mensagem que explica a mudança sem precisar abrir o código para entender.

---

## Exemplo

Ruim — um commit só, misturando assuntos diferentes, com mensagem genérica:

```txt
git commit -m "ajustes"
```

Esse commit pode conter uma correção de bug, uma mudança de estilo visual e uma nova função, tudo junto. Se algo nele causar um problema depois, não tem como desfazer só a parte problemática — é tudo ou nada.

Melhor — assuntos separados em commits diferentes, cada um com mensagem clara:

```txt
git commit -m "Corrige cálculo de frete para CEPs com 8 dígitos"
git commit -m "Adiciona validação de e-mail no formulário de cadastro"
git commit -m "Atualiza dependência do pacote de datas"
```

Cada commit, sozinho, já explica o que fez. Se a validação de e-mail tiver um bug, dá para desfazer só esse commit, sem afetar a correção de frete que estava no mesmo período.

---

## Boas práticas

- fazer commits pequenos e coerentes — cada commit trata de um assunto;
- escrever mensagens claras, que expliquem a mudança, não só "fix" ou "ajuste";
- evitar misturar assuntos diferentes no mesmo commit;
- revisar as alterações antes de enviar (`git diff` antes do commit ajuda a pegar coisa esquecida, como um `console.log` de debug);
- manter o `.gitignore` correto, para não versionar arquivo que não deveria;
- nunca versionar `.env`, senhas ou arquivos temporários.

---

## Commits

Mensagem simples, descrevendo a mudança:

```txt
Adiciona checklist inicial de AppSec
Corrige validação do formulário de contato
Atualiza documentação de deploy
```

Formato convencional (Conventional Commits), quando o time adota esse padrão:

```txt
feat: adiciona autenticação
fix: corrige erro no login
docs: atualiza README
refactor: reorganiza serviço de usuários
test: adiciona teste de permissão
```

O prefixo (`feat`, `fix`, `docs`...) ajuda a entender de longe o tipo de mudança, e ferramentas automatizadas podem usá-lo para gerar changelog.

---

## Branches

Estratégia simples, comum em projetos pequenos e médios:

```txt
main: produção ou versão estável
dev: integração de funcionalidades, quando o time precisa desse passo intermediário
feature/nome: branch para uma nova funcionalidade
fix/nome: branch para uma correção
```

A ideia é nunca desenvolver direto na `main` — qualquer mudança nasce numa branch separada e só volta para `main` depois de revisada (e, idealmente, passando pelo pipeline de CI).

---

## Erros comuns de quem está aprendendo

```txt
escrever mensagens de commit genéricas ("ajustes", "fix", "wip")
  que não dizem nada sobre o que mudou — o histórico vira inútil
  para quem precisa entender depois;
misturar uma correção de bug com uma funcionalidade nova no mesmo
  commit — dificulta reverter um sem o outro;
desenvolver direto na branch main, sem isolar o trabalho em
  progresso numa branch separada;
versionar arquivo de configuração local ou .env "por engano" e
  só perceber depois que já está no histórico remoto.
```

---

## Checklist

- [ ] O `.gitignore` está correto?
- [ ] O commit tem apenas um assunto principal?
- [ ] A mensagem explica a mudança?
- [ ] Segredos não foram versionados?
- [ ] README foi atualizado quando necessário?

---

## Para praticar

Olhe os últimos 5 commits que você fez num projeto seu (`git log --oneline -5`). Para cada um, pergunte: só de ler a mensagem, alguém que não viu o código entenderia o que mudou? Reescreva (para você mesmo, sem precisar alterar o histórico) como seria uma mensagem melhor para os que não passarem esse teste.

---

## Ver também / próxima aula

[ci-cd.md](ci-cd.md) (próxima aula) — o que acontece automaticamente cada vez que você envia um commit para o repositório compartilhado.
