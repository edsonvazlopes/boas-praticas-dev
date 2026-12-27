# Validação de Entrada

## Por que isso importa

Quase todo ataque contra uma aplicação web começa pelo mesmo lugar: um campo, um parâmetro ou um arquivo que o sistema aceitou sem checar de verdade o que estava recebendo. Um campo de busca que aceita comando SQL, um upload que aceita qualquer tipo de arquivo, um ID que o servidor aceita sem confirmar que pertence a quem está pedindo. Validação de entrada é a barreira que decide, antes de qualquer outra coisa, se aquele dado pode seguir adiante no sistema.

A regra de ouro é simples de enunciar e fácil de esquecer: toda entrada externa deve ser tratada como não confiável, até prova em contrário.

---

## O que conta como "entrada externa"

Não é só o que vem de um formulário. Qualquer dado que entra no sistema vindo de fora do seu próprio código é entrada externa:

```txt
formulários
query params (parte da URL depois do "?")
body JSON (corpo da requisição)
headers
cookies
uploads de arquivo
webhooks (chamadas que outros sistemas fazem para o seu)
dados vindos de APIs externas
```

O ponto comum entre todos: alguém ou algo fora do seu controle decidiu o conteúdo. Mesmo uma API "confiável" pode mudar o formato da resposta sem avisar, ou estar comprometida.

---

## Boas práticas

- validar tipo (é número? é texto? é booleano?);
- validar formato (parece um e-mail? parece um CPF?);
- validar tamanho (não é maior do que o esperado, não é vazio quando não deveria ser);
- validar faixa de valor (idade não pode ser negativa, preço não pode ser absurdo);
- normalizar dados quando necessário (espaços extras, letras maiúsculas/minúsculas);
- rejeitar campos inesperados — se o formulário tem 3 campos e chegou um quarto, isso é suspeito;
- usar bibliotecas de schema de validação (Zod, Yup, Joi e equivalentes) em vez de checagens manuais espalhadas;
- validar **também** no servidor, mesmo que o front-end já valide.

---

## Exemplo

Ruim — o servidor confia que o corpo da requisição já vem no formato esperado, sem checar nada:

```js
app.post('/usuarios', (req, res) => {
  const { email, idade } = req.body;
  db.usuarios.criar({ email, idade }); // idade pode ser texto, negativo, ausente...
});
```

Se `idade` chegar como `"abc"`, como `-5` ou simplesmente não existir, esse código só descobre o problema quando o banco reclamar — ou, pior, não reclama e grava um dado inválido.

Melhor — um schema declara as regras antes de qualquer dado tocar a lógica de negócio:

```js
const schemaUsuario = z.object({
  email: z.string().email(),
  idade: z.number().int().min(0).max(120),
});

app.post('/usuarios', (req, res) => {
  const resultado = schemaUsuario.safeParse(req.body);
  if (!resultado.success) {
    return res.status(400).json({ erro: 'Dados inválidos' });
  }
  db.usuarios.criar(resultado.data);
});
```

O schema documenta, num só lugar, exatamente o que é um dado válido — e rejeita qualquer coisa fora disso antes de chegar à regra de negócio.

Outros exemplos de regra de validação:

```txt
E-mail deve ter formato de e-mail.
Senha deve ter tamanho mínimo.
Valor monetário deve ser número positivo.
ID deve pertencer ao usuário autorizado.
Arquivo enviado deve ter tipo e tamanho permitidos.
```

---

## Erros comuns de quem está aprendendo

```txt
validar só no front-end e assumir que está protegido — qualquer pessoa
  chama a API direto, sem passar pela tela;
confiar no tipo "porque o front-end manda assim" — o servidor nunca
  deveria assumir o tipo de um dado que vem de fora, sempre confirmar;
esquecer de validar arquivo de upload (tipo, tamanho) e deixar
  qualquer arquivo ser salvo no servidor;
validar o formato mas não a permissão — confirmar que um ID "parece"
  válido não é o mesmo que confirmar que pertence a quem está pedindo;
aceitar campos extras sem perceber — um campo extra inesperado pode
  ser uma tentativa de sobrescrever um dado que não deveria ser
  alterável pelo usuário (ex.: um campo "role": "admin" escondido).
```

---

## Checklist

- [ ] Todas as entradas externas são validadas?
- [ ] O servidor valida mesmo que o front-end já valide?
- [ ] Campos extras inesperados são rejeitados?
- [ ] Uploads têm limite de tamanho e tipo controlados?
- [ ] IDs recebidos são conferidos contra a permissão do usuário autenticado?

---

## Para praticar

Escolha um formulário ou endpoint do seu projeto que recebe dados do usuário. Verifique:

1. Existe alguma validação no servidor (não só no front-end) para cada campo recebido?
2. O que acontece se você mandar um campo com tipo errado (texto onde se espera número) direto pela API, sem passar pela tela?
3. Se o servidor aceitar sem reclamar, adicione uma validação de schema (Zod ou equivalente da sua stack) cobrindo tipo, formato e tamanho de cada campo.

---

## Ver também / próxima aula

[autenticacao-autorizacao.md](autenticacao-autorizacao.md) (próxima aula) — depois de garantir que a entrada é válida, o próximo passo é garantir que só quem tem permissão acessa o recurso pedido. Ver também: [owasp-basico.md](owasp-basico.md), [secure-by-design.md](secure-by-design.md), [checklist-appsec.md](checklist-appsec.md).
