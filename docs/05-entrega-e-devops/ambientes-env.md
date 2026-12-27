# Ambientes e Variáveis de Ambiente

## Por que isso importa

Imagine que sua chave de acesso ao banco de produção está escrita direto dentro de um arquivo `.js` do projeto. Funciona — até alguém subir esse arquivo para um repositório público no GitHub, ou até você precisar usar uma chave diferente em homologação e descobrir que ela está espalhada em cinco arquivos. Misturar configuração com código é assim: parece prático no começo e vira um risco (ou uma dor de cabeça) depois.

Variáveis de ambiente existem para resolver exatamente isso: separar "o que o código faz" de "com quais dados e chaves ele roda agora".

---

## O que é, na prática

Variável de ambiente é um valor que vive fora do código-fonte — geralmente num arquivo `.env` local, ou configurado direto no painel do provedor de hospedagem — e que o programa lê em tempo de execução. Em vez de escrever a chave da API direto no código, você escreve `process.env.API_KEY` (ou equivalente na sua linguagem) e o valor real fica guardado em outro lugar.

Isso permite rodar o **mesmo código** em ambientes diferentes, cada um com sua própria configuração:

```txt
development: ambiente local, na sua máquina
test: ambiente usado pelos testes automatizados
staging: ambiente de homologação, o mais parecido possível com produção
production: ambiente real, usado pelos usuários finais
```

O código que calcula um desconto é o mesmo em todos os ambientes. O que muda é, por exemplo, qual banco de dados ele acessa ou qual chave de API ele usa.

---

## Exemplo

Ruim — chave de API escrita direto no código, igual em todo lugar:

```js
const apiKey = "sk_live_8f3a9d2c1b";
fetch(`https://api.pagamento.com/cobrar?key=${apiKey}`);
```

Esse código tem dois problemas: se for versionado no Git, a chave fica exposta para sempre no histórico (mesmo que você apague depois). E não existe separação entre testar e cobrar de verdade — a chave de produção é a única que existe.

Melhor — a chave vem de uma variável de ambiente, configurada separadamente em cada lugar onde o código roda:

```js
const apiKey = process.env.PAGAMENTO_API_KEY;
fetch(`https://api.pagamento.com/cobrar?key=${apiKey}`);
```

Em desenvolvimento, `PAGAMENTO_API_KEY` aponta para uma chave de teste do provedor de pagamento. Em produção, aponta para a chave real. O código não muda — só a configuração ao redor dele.

---

## Boas práticas

- não versionar o arquivo `.env` (ele entra no `.gitignore`);
- criar um `.env.example` com os nomes das variáveis, sem os valores reais — assim quem clona o projeto sabe o que precisa configurar;
- documentar o que cada variável faz, principalmente as que não são autoexplicativas;
- usar nomes claros (`DATABASE_URL` em vez de `DB1`);
- usar segredos diferentes por ambiente — a chave de produção nunca deve ser a mesma usada em desenvolvimento;
- rotacionar (trocar) qualquer chave que tenha sido exposta acidentalmente, mesmo que pareça pouco provável que alguém tenha visto;
- não copiar segredo de produção para rodar localmente "só para testar uma vez".

---

## Erros comuns de quem está aprendendo

```txt
versionar o .env "só essa vez, depois eu removo" — uma vez no
  histórico do Git, o segredo continua lá mesmo se o arquivo for
  apagado depois;
usar a mesma chave de API em desenvolvimento e produção — um erro
  ao testar localmente pode afetar dados reais;
deixar o .env.example desatualizado — quem clona o projeto não
  sabe quais variáveis precisa configurar, e descobre só quando
  o app quebra;
dar nome genérico à variável (CHAVE, URL, TOKEN) sem indicar
  para que serve.
```

---

## Checklist

- [ ] `.env` está fora do Git?
- [ ] `.env.example` existe?
- [ ] Variáveis novas foram documentadas?
- [ ] Produção e desenvolvimento usam chaves diferentes?
- [ ] Segredos foram configurados no provedor de deploy?

---

## Para praticar

No seu projeto atual:

1. Abra o `.gitignore` e confirme que `.env` está nele. Se não estiver, adicione.
2. Verifique se existe um `.env.example`. Se não existir, crie um listando os nomes das variáveis que o projeto usa, sem os valores reais.
3. Escolha uma variável do seu `.env` e escreva, em uma linha, o que ela faz — se você não souber explicar, é sinal de que falta documentação ali.

---

## Ver também / próxima aula

[checklist-pre-deploy.md](checklist-pre-deploy.md) (próxima aula) — o checklist que você roda antes de publicar, e que inclui conferir as variáveis de ambiente. Ver também: [gestao-de-segredos.md](../02-seguranca-appsec/gestao-de-segredos.md).
