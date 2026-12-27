# Secure by Design

## Por que isso importa

A maioria das falhas de segurança que aparecem em produção não vêm de um ataque sofisticado — vêm de uma decisão de design que assumiu que "ninguém vai tentar isso". Alguém troca um ID na URL e vê dados de outra pessoa. Alguém chama a API diretamente, sem passar pela tela, e descobre que a validação só existia no front-end. Esses problemas não aparecem revisando o código de cabeça fria depois — eles aparecem porque, no momento de desenhar a funcionalidade, ninguém perguntou "o que acontece se isso for usado de um jeito que eu não esperava?".

Secure by Design é justamente fazer essa pergunta enquanto a funcionalidade está sendo desenhada, não depois que ela já está em produção.

---

## Ideia central

```txt
Segurança é requisito de projeto.
Não é acabamento.
```

Acabamento é algo que você adiciona no fim, se der tempo. Requisito é algo sem o qual a funcionalidade não está pronta — mesmo que "funcione" no caminho feliz.

---

## Exemplo

Imagine um endpoint que devolve os dados de um pedido para o usuário que está logado:

Ruim — confia que o `userId` que vem do corpo da requisição é verdadeiro:

```js
app.get('/pedidos/:id', (req, res) => {
  const pedido = db.pedidos.find(req.params.id);
  res.json(pedido); // qualquer usuário logado pode ver o pedido de qualquer ID
});
```

Quem desenhou esse endpoint pensou no caminho feliz: o usuário pede o próprio pedido pela tela. Mas a API não impede que alguém troque o `id` na URL e veja o pedido de outra pessoa — porque nada nesse código verifica *de quem* é o pedido.

Melhor — a permissão é verificada no servidor, usando o usuário autenticado da sessão, não um dado que veio da requisição:

```js
app.get('/pedidos/:id', autenticarUsuario, (req, res) => {
  const pedido = db.pedidos.find(req.params.id);
  if (!pedido || pedido.userId !== req.usuarioAutenticado.id) {
    return res.status(404).json({ erro: 'Pedido não encontrado' });
  }
  res.json(pedido);
});
```

A diferença não é "ter mais código" — é ter pensado, antes de escrever o endpoint, na pergunta "o que impede alguém de ver o pedido de outra pessoa?".

---

## Práticas

- mapear quais dados o sistema coleta e quais são sensíveis;
- definir, para cada dado, quem pode ver e quem pode alterar;
- validar toda entrada no servidor — o front-end pode ajudar na experiência, mas nunca é a barreira de segurança;
- proteger rotas no servidor com autenticação e autorização, não só esconder o botão na tela;
- usar autenticação confiável (ver [autenticacao-autorizacao.md](autenticacao-autorizacao.md));
- aplicar mínimo privilégio — cada parte do sistema só acessa o que precisa para fazer seu trabalho;
- registrar eventos importantes sem registrar dado sensível;
- planejar o que fazer quando (não "se") algo der errado — quem é avisado, como se investiga, como se recupera.

---

## Perguntas úteis ao desenhar uma funcionalidade

```txt
Quais dados essa funcionalidade coleta ou expõe?
Quem deveria poder ver esses dados? Quem deveria poder alterá-los?
Que ação exige usuário autenticado?
Que ação exige uma permissão específica, além de estar autenticado?
O que acontece se essa API for chamada diretamente, sem passar pela tela?
O que acontece se alguém trocar um ID, um parâmetro ou um valor oculto
  do formulário?
```

Fazer essas perguntas antes de implementar custa minutos. Descobrir a resposta depois que está em produção custa um incidente.

---

## Erros comuns de quem está aprendendo

```txt
validar só no front-end e assumir que "ninguém vai chamar a API direto"
  — qualquer pessoa com as ferramentas de desenvolvedor do navegador
  chama a API direto;
confiar em um ID que vem do cliente (body, query string, formulário)
  para decidir o que mostrar, em vez de usar o usuário autenticado
  pelo servidor;
pensar em segurança só na revisão final, quando já é mais caro mudar
  a estrutura da funcionalidade;
achar que "o usuário não vai pensar em fazer isso" é uma defesa —
  não é, é uma aposta.
```

---

## Checklist

- [ ] Dados sensíveis foram identificados?
- [ ] Para cada dado, ficou definido quem pode ver e quem pode alterar?
- [ ] Regras de acesso são verificadas no servidor, não só escondidas na interface?
- [ ] Entradas são validadas no servidor?
- [ ] Segredos estão fora do código-fonte?
- [ ] Logs não expõem dados sensíveis?
- [ ] Existe um plano mínimo de resposta para quando algo der errado?

---

## Para praticar

Escolha um endpoint ou uma rota do seu projeto que recebe um ID (de pedido, de usuário, de documento). Pergunte:

1. O que acontece se eu trocar esse ID por um que não é meu?
2. Em algum lugar do servidor existe uma verificação de que o recurso pertence a quem está pedindo, ou a verificação existe só na tela?
3. Se a resposta for "só na tela", esse é um achado real — registre como faria numa auditoria (ver [checklist-appsec.md](checklist-appsec.md)).

---

## Ver também / próxima aula

[checklist-appsec.md](checklist-appsec.md) (próxima aula) — checklist prático para aplicar essas ideias num projeto real. Ver também: [owasp-basico.md](owasp-basico.md), [autenticacao-autorizacao.md](autenticacao-autorizacao.md), [validacao-entrada.md](validacao-entrada.md).
