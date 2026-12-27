# Autenticação e Autorização

## Por que isso importa

Em 2021, uma falha conhecida (CVE pública, não segredo de ninguém) em um sistema popular permitia trocar um número na URL e ver dados de qualquer outro usuário — porque o sistema confirmava *quem* estava logado, mas nunca verificava se aquele usuário tinha permissão para ver *aquele* dado específico. Duas perguntas diferentes, e o time só tinha respondido a primeira. É exatamente o tipo de furo que confundir autenticação com autorização produz: o sistema sabe quem você é, mas não checa o que você pode fazer.

---

## Duas perguntas diferentes

```txt
Autenticação: quem é você?
Autorização:  o que você pode fazer?
```

São etapas separadas, e cada uma falha de um jeito diferente. Um sistema pode autenticar perfeitamente (login funciona, senha é validada, sessão é segura) e ainda ter um furo grave de autorização (qualquer usuário logado acessa dados de qualquer outro). Tratar as duas como "a mesma coisa" é o erro mais comum nessa área.

---

## Autenticação

Autenticação cuida de comprovar identidade: login, senha, sessão, token, recuperação de senha.

Boas práticas:

- usar bibliotecas e serviços confiáveis (Auth.js, Clerk, Supabase Auth, Cognito...) em vez de implementar hash e sessão do zero;
- armazenar senha com hash forte (bcrypt, argon2 — nunca texto puro, nunca um hash fraco como MD5 ou SHA1 sem salt);
- proteger a sessão (cookie `httpOnly`, `secure`, expiração razoável);
- limitar tentativas de login abusivas (rate limiting) para dificultar força bruta;
- não revelar, na recuperação de senha, se um e-mail existe ou não na base — a mensagem deve ser igual nos dois casos;
- usar HTTPS sempre, sem exceção, mesmo em ambiente de teste exposto.

---

## Autorização

Autorização cuida de permissões: depois que o sistema sabe quem você é, o que você pode ver e alterar?

Boas práticas:

- verificar a permissão **no servidor**, sempre, em toda rota que devolve ou altera dado sensível;
- nunca confiar apenas no front-end escondendo um botão ou uma tela — quem sabe usar as ferramentas de desenvolvedor do navegador contorna isso em segundos;
- aplicar mínimo privilégio: cada usuário (e cada parte do sistema) só acessa o que precisa para sua função, nada além;
- registrar ações sensíveis (quem alterou o quê, quando);
- testar explicitamente o caminho de "acesso negado" — não só o caminho feliz de quem tem permissão.

---

## Exemplo

Ruim — o servidor confirma que existe um usuário logado, mas não confirma que o pedido pertence a ele:

```js
app.get('/pedidos/:id', autenticarUsuario, (req, res) => {
  const pedido = db.pedidos.find(req.params.id);
  res.json(pedido); // autenticado != autorizado a ver ESSE pedido
});
```

Esse código respondeu "quem é você?" (o middleware `autenticarUsuario` resolveu isso) mas nunca respondeu "você pode ver este pedido específico?". Qualquer usuário logado, trocando o `id` na URL, vê o pedido de outra pessoa.

Melhor — depois de autenticar, o código ainda verifica se o recurso pedido pertence a quem está pedindo:

```js
app.get('/pedidos/:id', autenticarUsuario, (req, res) => {
  const pedido = db.pedidos.find(req.params.id);
  if (!pedido || pedido.userId !== req.usuarioAutenticado.id) {
    return res.status(404).json({ erro: 'Pedido não encontrado' });
  }
  res.json(pedido);
});
```

Autenticação e autorização aparecem como duas verificações distintas: uma confirma identidade, a outra confirma permissão sobre aquele dado específico.

---

## Erros comuns de quem está aprendendo

```txt
achar que "tem login" significa "está seguro" — autenticação sem
  autorização ainda deixa qualquer usuário ver dado de outro;
verificar permissão só no front-end (esconder botão, ocultar menu)
  e nunca repetir a verificação no servidor;
usar o ID que vem do corpo da requisição ou da URL para decidir o que
  mostrar, em vez de cruzar com o usuário autenticado pela sessão;
guardar senha em texto puro "só durante o desenvolvimento" — esse
  hábito vaza para produção com frequência maior do que parece;
testar apenas o login funcionando, nunca testar o que acontece quando
  alguém sem permissão tenta acessar algo que não é seu.
```

---

## Checklist

- [ ] Rotas privadas exigem login?
- [ ] A permissão é conferida no servidor, não só na interface?
- [ ] Usuário comum não acessa área administrativa?
- [ ] Tokens e sessões expiram?
- [ ] Senhas não são armazenadas em texto puro (hash forte: bcrypt/argon2)?
- [ ] Recuperação de senha é segura e não revela se o e-mail existe?

---

## Para praticar

Escolha uma rota do seu projeto que recebe um ID (de pedido, perfil, documento) e está protegida por login. Responda, olhando o código:

1. Existe alguma linha que verifica se o recurso pedido pertence ao usuário autenticado, ou o código só confirma que existe alguém logado?
2. Se você trocar o ID na URL por um que não é seu (usando outra conta de teste), o que o servidor devolve?
3. Se a resposta foi "o dado de outra pessoa", corrija adicionando a verificação de dono do recurso, como no exemplo acima.

---

## Ver também / próxima aula

[gestao-de-segredos.md](gestao-de-segredos.md) (próxima aula) — depois de autenticar e autorizar corretamente, o próximo cuidado é proteger as credenciais e chaves que o sistema usa por dentro. Ver também: [secure-by-design.md](secure-by-design.md), [validacao-entrada.md](validacao-entrada.md), [checklist-appsec.md](checklist-appsec.md).
