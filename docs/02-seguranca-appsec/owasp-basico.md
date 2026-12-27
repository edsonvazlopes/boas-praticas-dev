# OWASP Básico para Projetos Web

## Por que isso importa

A maioria dos ataques que acontecem contra sites e sistemas web não usa nenhuma técnica exótica — usa um pequeno conjunto de falhas que se repete projeto após projeto: alguém esquece de checar permissão no servidor, alguém deixa uma dependência desatualizada com vulnerabilidade conhecida, alguém monta uma query concatenando texto do usuário direto no SQL. A OWASP (Open Worldwide Application Security Project) é uma organização sem fins lucrativos que cataloga esses padrões recorrentes desde os anos 2000 — e mantém uma lista, atualizada periodicamente, dos riscos mais comuns em aplicações web: a OWASP Top 10.

Conhecer essa lista não é decorar nomes técnicos. É reconhecer, antes de escrever o código, os erros que mais derrubam sistemas reais.

---

## O que é a OWASP Top 10

É um ranking dos riscos de segurança mais frequentes e mais graves encontrados em aplicações web, baseado em dados reais de incidentes e pesquisas com especialistas. Não é uma lei nem uma certificação — é uma referência prática para saber onde focar atenção primeiro.

```txt
controle de acesso quebrado    — usuário acessa dado/ação que não devia
falhas criptográficas          — dado sensível mal protegido (sem hash, sem TLS)
injeção                        — entrada do usuário interpretada como comando (SQL, etc.)
configuração insegura          — padrões de fábrica, recursos desnecessários expostos
componentes vulneráveis        — dependência desatualizada com falha conhecida
falhas de autenticação         — login, senha ou sessão mal implementados
logs insuficientes             — ataque acontece e ninguém percebe a tempo
```

Esta lista resume as categorias mais relevantes para projetos pequenos e médios — a lista oficial completa tem mais itens e detalhes técnicos, mas estes são os que mais aparecem no dia a dia de quem está aprendendo.

---

## Exemplo: injeção

Ruim — a entrada do usuário é concatenada direto na query, então ela pode ser manipulada para mudar o comando SQL:

```js
const query = `SELECT * FROM usuarios WHERE email = '${emailDigitado}'`;
db.execute(query);
```

Se `emailDigitado` for algo como `' OR '1'='1`, a condição da query muda e pode devolver todos os usuários da tabela, não só um. Isso é injeção: a entrada deixou de ser "um dado" e passou a ser "parte do comando".

Melhor — a entrada é passada como parâmetro, nunca concatenada como texto do comando:

```js
const query = 'SELECT * FROM usuarios WHERE email = ?';
db.execute(query, [emailDigitado]);
```

Com parâmetro, o banco trata `emailDigitado` sempre como um valor de dado, nunca como parte da estrutura do comando SQL — não importa o que o usuário digitar.

---

## Práticas mínimas

- validar dados de entrada (ver [validacao-entrada.md](validacao-entrada.md));
- escapar ou codificar saída quando necessário, para evitar que dado vire código (XSS);
- proteger rotas privadas e conferir autorização no servidor (ver [autenticacao-autorizacao.md](autenticacao-autorizacao.md));
- usar HTTPS sempre;
- armazenar senhas com hash forte;
- manter dependências atualizadas e auditadas (ver [supply-chain-security.md](supply-chain-security.md));
- configurar headers de segurança (CSP, X-Frame-Options, entre outros);
- não expor stack trace ou detalhe interno do sistema na resposta ao usuário final.

---

## Erros comuns de quem está aprendendo

```txt
achar que OWASP é "só para sistema grande" — qualquer projeto com
  formulário, login ou banco de dados já está exposto a essas categorias;
montar query concatenando texto do usuário em vez de usar parâmetro
  (consulta parametrizada / prepared statement / ORM bem configurado);
testar só o caminho feliz e nunca tentar "quebrar" a própria
  funcionalidade antes de considerá-la pronta;
deixar dependência desatualizada porque "está funcionando" — funcionar
  hoje não significa estar livre de vulnerabilidade conhecida.
```

---

## Checklist

- [ ] Há validação de entrada?
- [ ] Há controle de acesso, verificado no servidor?
- [ ] Permissões são testadas (incluindo o caminho de acesso negado)?
- [ ] Senhas usam hash adequado?
- [ ] Dependências foram verificadas quanto a vulnerabilidades conhecidas?
- [ ] Variáveis sensíveis estão protegidas (fora do código-fonte)?
- [ ] Ambientes de teste não estão públicos indevidamente?

---

## Para praticar

Escolha uma tela do seu projeto com um formulário ou uma busca que monta alguma consulta a banco de dados. Verifique:

1. A consulta usa parâmetro (`?` ou equivalente do seu ORM) ou concatena texto do usuário direto na string do comando?
2. Se concatena, reescreva usando parâmetro, como no exemplo acima.
3. Rode `npm audit` (ou equivalente da sua stack) no projeto e veja se aparece alguma vulnerabilidade conhecida em dependência usada.

---

## Ver também / próxima aula

[validacao-entrada.md](validacao-entrada.md) (próxima aula) — boa parte dos riscos da OWASP Top 10 (injeção, XSS) começa numa entrada que não foi validada corretamente. Ver também: [secure-by-design.md](secure-by-design.md), [autenticacao-autorizacao.md](autenticacao-autorizacao.md), [checklist-appsec.md](checklist-appsec.md).
