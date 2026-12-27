# Modelagem de Dados

## Por que isso importa

É comum achar que "dados" só importa em sistema grande, com banco complexo. Mas até um site simples com formulário de contato coleta dado: nome, e-mail, talvez telefone. Se ninguém parou para pensar onde esse dado fica salvo, quem pode acessar, e por quanto tempo ele precisa ficar guardado, o projeto já está exposto a um problema — vazamento, dado pessoal guardado sem necessidade, ou simplesmente perda de informação porque não existe backup.

Pensar em dados desde o início é mais barato do que descobrir, depois que o sistema está em produção, que ninguém sabe quais dados existem ou onde eles estão.

---

## O que entra nesse pilar

Modelar dados é responder, antes de criar a primeira tabela, um conjunto de perguntas:

```txt
Quais dados existem?
Onde ficam?
Quem pode acessar?
Tem backup?
Tem exportação?
Tem retenção?
Tem dado pessoal?
```

Em sistemas como plataformas financeiras, acadêmicas ou canais privados, esse pilar é central — o sistema basicamente *é* os dados que ele guarda. Em sites públicos mais simples, ele ainda aparece em formulários de contato, analytics, newsletter e cookies. Ver [privacidade-lgpd.md](../02-seguranca-appsec/privacidade-lgpd.md) para a parte legal/consentimento desses dados — modelagem de dados decide *como* o dado é guardado, privacidade decide *se* ele pode ser coletado e com qual base legal.

---

## Exemplo

Ruim — a tabela nasce direto da tela, sem ninguém pensar nas entidades por trás dela:

```sql
CREATE TABLE cadastro (
  id SERIAL PRIMARY KEY,
  nome TEXT,
  endereco TEXT,
  produtos TEXT,
  total TEXT
);
```

Os "produtos" de um pedido virando uma coluna de texto único significa que, depois, alguém vai precisar quebrar essa string para descobrir quantos produtos tinha, quais eram e qual o preço de cada um — um problema que poderia ter sido evitado desde o início.

Melhor — as entidades reais (cliente, pedido, item de pedido) são mapeadas antes da tabela existir:

```sql
CREATE TABLE clientes (
  id SERIAL PRIMARY KEY,
  nome TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL
);

CREATE TABLE pedidos (
  id SERIAL PRIMARY KEY,
  cliente_id INTEGER NOT NULL REFERENCES clientes(id),
  criado_em TIMESTAMP NOT NULL DEFAULT now()
);

CREATE TABLE itens_pedido (
  id SERIAL PRIMARY KEY,
  pedido_id INTEGER NOT NULL REFERENCES pedidos(id),
  produto_nome TEXT NOT NULL,
  preco_unitario NUMERIC(10,2) NOT NULL,
  quantidade INTEGER NOT NULL
);
```

Agora "quantos produtos teve o pedido 42" é uma consulta direta, não um parser de string.

---

## Modelagem

- entidades principais mapeadas antes de criar tabelas — pense no "o quê" antes do "como";
- relacionamentos e cardinalidade definidos (um cliente tem muitos pedidos, um pedido tem muitos itens);
- escolha de banco (relacional, documento, chave-valor) justificada pelo caso de uso, não por modismo — um banco relacional não é "antiquado" e um banco de documentos não é automaticamente "mais moderno e melhor", cada um resolve um tipo de problema diferente;
- migrações versionadas e reversíveis — toda mudança de estrutura do banco deve poder ser desfeita se algo der errado.

---

## Erros comuns de quem está aprendendo

```txt
criar a tabela copiando exatamente os campos do formulário da tela,
  sem pensar se aquilo representa bem a entidade do negócio;
guardar uma lista de coisas como texto separado por vírgula em vez
  de criar uma tabela relacionada — dificulta consultar, validar e
  alterar item por item depois;
escolher o banco de dados porque "é o que está em alta" sem
  considerar se o tipo de dado e de consulta do projeto combina
  com aquele banco;
não pensar em backup e retenção até o dia em que alguém perde dados
  de verdade ou pede para apagar os próprios dados (direito do
  titular, ver privacidade-lgpd.md) e não há como localizar tudo.
```

---

## Checklist

- [ ] Os dados coletados foram listados.
- [ ] As entidades principais foram mapeadas.
- [ ] Foi definido onde os dados serão armazenados.
- [ ] Foi definido quem pode acessar os dados.
- [ ] Existe política de backup.
- [ ] Existe política de retenção ou exclusão.
- [ ] Foi verificado se há dados pessoais ou sensíveis.
- [ ] Existe possibilidade de exportar ou migrar os dados.
- [ ] Migrações são versionadas.

---

## Para praticar

Escolha uma tela ou formulário do seu projeto que salva dados (cadastro, pedido, contato).

1. Liste todos os dados que essa tela coleta.
2. Para cada dado, pergunte: isso é parte de uma entidade já existente, ou é uma entidade nova que merece sua própria tabela?
3. Verifique se algum desses dados é pessoal ou sensível, e se existe uma resposta clara para "quem pode acessar isso" e "por quanto tempo ele fica guardado".

---

## Ver também / próxima aula

[checklist-arquitetura.md](checklist-arquitetura.md) (próxima aula) — reúne, em formato de checklist, as decisões de arquitetura e dados que devem ser tomadas no início de um projeto. Ver também: [ddd.md](ddd.md), [privacidade-lgpd.md](../02-seguranca-appsec/privacidade-lgpd.md).
