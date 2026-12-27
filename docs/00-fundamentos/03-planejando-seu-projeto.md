# PROJECT_STARTER — Template de planejamento inicial de projeto

> Use este documento antes de iniciar o desenvolvimento de um novo sistema.
>
> A ideia é transformar uma ideia vaga em um MVP claro, dividido em blocos, regras, fluxos, dados, riscos e tarefas executáveis.
>
> Antes de pedir código para IA, preencha este arquivo. Se for utilizar IA, peça para implementar apenas um bloco por vez.

---

# 1. Identidade do projeto

## Nome provisório

```text
Nome do projeto:
```

## Descrição curta

Explique o projeto em uma frase.

```text
Este sistema serve para...
```

## Descrição completa

Explique o problema, o público e o valor do sistema.

```text
O projeto existe porque...
Ele será usado por...
Ele resolve...
Ele não pretende...
```

## Categoria do sistema

Marque ou descreva:

```text
[ ] sistema administrativo
[ ] sistema educacional
[ ] sistema financeiro
[ ] sistema de conteúdo
[ ] sistema de autenticação/acesso
[ ] sistema de automação
[ ] sistema de consulta
[ ] outro:
```

---

# 2. Problema real

## Qual problema estou tentando resolver?

```text
Problema:
```

## Quem sente esse problema?

```text
Usuários afetados:
```

## Como esse problema é resolvido hoje?

```text
Solução atual:
```

## Por que a solução atual é insuficiente?

```text
Limitações atuais:
```

## O que muda se este projeto funcionar?

```text
Resultado desejado:
```

---

# 3. Objetivo do MVP

O MVP deve ser a menor versão útil do sistema.

## O que o MVP precisa fazer obrigatoriamente?

```text
1.
2.
3.
4.
5.
```

## O que o MVP NÃO precisa fazer agora?

```text
1.
2.
3.
4.
5.
```

## Qual é o fluxo mínimo que prova que o sistema funciona?

Exemplo genérico:

```text
usuário cria conta
↓
usuário cadastra item
↓
sistema processa item
↓
usuário consulta resultado
```

Fluxo deste projeto:

```text
[ator inicial]
↓
[ação principal]
↓
[processamento]
↓
[resultado]
↓
[confirmação de valor]
```

## Critério de sucesso do MVP

```text
O MVP será considerado válido quando...
```

---

# 4. Usuários e papéis

Liste os tipos de usuário do sistema.

## Papéis previstos

```text
ADMIN
- pode:
- não pode:

USUARIO_COMUM
- pode:
- não pode:

VISITANTE
- pode:
- não pode:

OUTRO_PAPEL
- pode:
- não pode:
```

## Regras de acesso

```text
Quem pode criar dados?
Quem pode editar dados?
Quem pode excluir dados?
Quem pode visualizar dados?
Quem pode publicar, confirmar ou aprovar dados?
Quem administra o sistema?
Quem pode bloquear ou remover usuários?
Quem pode acessar dados sensíveis?
```

## Matriz simples de permissões

| Recurso/Ação | Visitante | Usuário | Admin | Outro |
|---|---:|---:|---:|---:|
| Ver página inicial |  |  |  |  |
| Criar registro |  |  |  |  |
| Editar registro próprio |  |  |  |  |
| Editar registro de outro usuário |  |  |  |  |
| Excluir registro |  |  |  |  |
| Administrar usuários |  |  |  |  |
| Ver relatórios |  |  |  |  |

---

# 5. Diagrama de blocos do sistema

Pense como em elétrica: cada bloco tem entrada, processamento e saída.

## Visão geral

```text
[Usuário]
   ↓
[Interface Web]
   ↓
[API / Backend]
   ↓
[Regras de Negócio]
   ↓
[Banco de Dados]
   ↓
[Resultado para o Usuário]
```

## Bloco 1 — Interface

Responsabilidade:

```text
Exibir telas, receber entradas e mostrar resultados.
```

Entradas:

```text
Cliques, formulários, navegação, uploads, filtros, buscas.
```

Saídas:

```text
Requisições para API, mensagens visuais, telas atualizadas.
```

Regras:

```text
- 
- 
- 
```

---

## Bloco 2 — Autenticação

Responsabilidade:

```text
Identificar quem é o usuário.
```

Entradas:

```text
E-mail, senha, código temporário, token, sessão ou provedor externo.
```

Saídas:

```text
Sessão criada, sessão rejeitada, logout ou renovação de sessão.
```

Regras:

```text
- 
- 
- 
```

---

## Bloco 3 — Autorização

Responsabilidade:

```text
Decidir o que o usuário pode acessar ou modificar.
```

Entradas:

```text
Usuário autenticado, perfil, recurso solicitado, contexto do recurso.
```

Saídas:

```text
Permitir, negar, redirecionar ou registrar tentativa indevida.
```

Regras:

```text
- 
- 
- 
```

---

## Bloco 4 — Regras de negócio

Responsabilidade:

```text
Aplicar as decisões centrais do sistema.
```

Entradas:

```text
Dados enviados pelo usuário e dados já existentes no banco.
```

Saídas:

```text
Dados validados, erro, cálculo, publicação, aprovação ou ação concluída.
```

Regras principais:

```text
1.
2.
3.
4.
5.
```

---

## Bloco 5 — Banco de dados

Responsabilidade:

```text
Persistir dados do sistema.
```

Entidades principais:

```text
- User
- Role
- Item
- Registro
- Log
```

Regras:

```text
- O que nunca pode ser apagado sem rastreabilidade?
- O que precisa de histórico?
- O que pode ser arquivado?
- O que é dado sensível?
- O que pode ser público?
```

---

## Bloco 6 — Integrações externas

Responsabilidade:

```text
Comunicar com serviços externos.
```

Exemplos:

```text
- SMTP
- API de pagamento
- armazenamento de arquivos
- serviço de autenticação
- webhook
- API de terceiros
```

Para cada integração:

```text
Nome:
Finalidade:
Dados enviados:
Dados recebidos:
Risco:
Fallback se falhar:
```

---

## Bloco 7 — Administração

Responsabilidade:

```text
Permitir gestão do sistema.
```

Funções administrativas:

```text
1.
2.
3.
4.
```

Riscos administrativos:

```text
- 
- 
- 
```

---

## Bloco 8 — Logs e auditoria

Responsabilidade:

```text
Registrar ações importantes.
```

Eventos que devem gerar log:

```text
- login
- logout
- criação
- edição
- exclusão
- publicação
- importação
- exportação
- falha de acesso
- erro relevante
```

Dados que NÃO devem aparecer em log:

```text
- senha
- token
- código temporário
- chave secreta
- dados pessoais desnecessários
```

---

# 6. Fluxos principais

## Fluxo 1 — Primeiro acesso

```text
usuário acessa sistema
↓
sistema apresenta tela inicial
↓
usuário inicia login
↓
sistema valida identidade
↓
usuário entra na área correta
```

## Fluxo 2 — Ação principal do sistema

```text
usuário autenticado
↓
executa ação principal
↓
backend valida permissão
↓
backend processa dados
↓
banco registra resultado
↓
usuário recebe confirmação
```

## Fluxo 3 — Administração

```text
admin acessa painel
↓
admin cria ou configura recurso
↓
backend valida permissão
↓
sistema registra ação
↓
recurso fica disponível
```

## Fluxo 4 — Erro ou exceção

```text
usuário tenta ação inválida
↓
backend bloqueia ou rejeita
↓
sistema mostra mensagem clara
↓
evento pode ser registrado
```

## Fluxo específico do projeto

```text
[descreva aqui]
```

---

# 7. Dados do sistema

## Entidades principais

Para cada entidade, preencher:

```text
Nome:
O que representa:
Campos principais:
Quem cria:
Quem edita:
Quem visualiza:
Quem exclui:
Precisa de histórico?
É dado sensível?
```

## Entidade 1

```text
Nome:
Descrição:
Campos:
Relações:
Regras:
```

## Entidade 2

```text
Nome:
Descrição:
Campos:
Relações:
Regras:
```

## Entidade 3

```text
Nome:
Descrição:
Campos:
Relações:
Regras:
```

---

# 8. Segurança inicial

## Dados sensíveis

```text
Quais dados não podem vazar?
```

## Ações perigosas

```text
Quais ações podem causar dano se forem feitas por usuário errado?
```

## Regras mínimas de segurança

```text
- autenticação obrigatória para rotas privadas;
- autorização sempre no backend;
- segredos fora do Git;
- banco real fora do Git;
- uploads reais fora do Git;
- logs sem senha, token ou código;
- validação de entrada no backend;
- rate limit em login ou ações sensíveis;
- backups antes de operações destrutivas.
```

## Rotas críticas

```text
/login
/api/auth/*
/admin
/api/admin/*
```

## Política de segredos

```text
Onde ficam variáveis de ambiente?
Onde ficam senhas?
O que nunca será versionado?
Como trocar segredo se vazar?
```

---

# 9. Telas do MVP

Liste apenas as telas necessárias para o MVP.

## Tela 1

```text
Nome:
Rota:
Usuário:
Objetivo:
Campos:
Ações:
Dados exibidos:
Regras:
```

## Tela 2

```text
Nome:
Rota:
Usuário:
Objetivo:
Campos:
Ações:
Dados exibidos:
Regras:
```

## Tela 3

```text
Nome:
Rota:
Usuário:
Objetivo:
Campos:
Ações:
Dados exibidos:
Regras:
```

## Tela 4

```text
Nome:
Rota:
Usuário:
Objetivo:
Campos:
Ações:
Dados exibidos:
Regras:
```

---

# 10. APIs do MVP

Liste as APIs necessárias.

## Endpoint 1

```text
Método:
Rota:
Objetivo:
Usuário permitido:
Entrada:
Saída:
Validações:
Erros possíveis:
```

## Endpoint 2

```text
Método:
Rota:
Objetivo:
Usuário permitido:
Entrada:
Saída:
Validações:
Erros possíveis:
```

## Endpoint 3

```text
Método:
Rota:
Objetivo:
Usuário permitido:
Entrada:
Saída:
Validações:
Erros possíveis:
```

## Regras gerais das APIs

```text
- Toda API privada valida sessão.
- Toda API privada valida autorização.
- Toda entrada é validada no backend.
- O frontend não recebe dados que não pode ver.
- Erros devem ser claros, mas sem vazar informações sensíveis.
```

---

# 11. Stack inicial

## Frontend

```text
Framework:
Linguagem:
Estilo/CSS:
Componentes:
```

## Backend

```text
Framework:
Linguagem:
```

## Banco

```text
Banco inicial:
ORM:
Motivo:
```

## Deploy

```text
Ambiente local:
Ambiente produção:
Domínio:
Proxy/túnel:
```

## Serviços externos

```text
SMTP:
Storage:
Pagamentos:
Autenticação externa:
Outros:
```

---

# 12. Estrutura inicial de pastas

Proposta inicial:

```text
src/
  app/
  components/
  lib/

prisma/
  schema.prisma
  seed.ts

docs/
  00-planejamento-inicial.md
  01-regras-de-negocio.md
  02-arquitetura.md
  03-banco-de-dados.md
  04-apis.md
  05-telas-e-fluxos.md
  06-seguranca.md
  07-testes.md
  08-tarefas.md

samples/
```

Estrutura adotada no projeto:

```text
[preencher]
```

---

# 13. Divisão em blocos de implementação

Cada bloco deve poder ser pedido separadamente para a IA.

## Bloco 1 — Base do projeto

Objetivo:

```text
Criar estrutura inicial do projeto, dependências, ambiente e primeira tela.
```

Critério de aceite:

```text
- projeto roda localmente;
- página inicial abre;
- build passa.
```

---

## Bloco 2 — Banco de dados

Objetivo:

```text
Criar modelos iniciais e seed fictício.
```

Critério de aceite:

```text
- schema definido;
- banco criado localmente;
- seed executa;
- dados fictícios aparecem.
```

---

## Bloco 3 — Autenticação

Objetivo:

```text
Permitir login/logout.
```

Critério de aceite:

```text
- usuário entra;
- sessão é criada;
- usuário sai;
- rotas privadas são protegidas.
```

---

## Bloco 4 — Autorização

Objetivo:

```text
Aplicar permissões por perfil.
```

Critério de aceite:

```text
- perfil correto acessa;
- perfil incorreto é bloqueado;
- backend valida tudo.
```

---

## Bloco 5 — Funcionalidade principal

Objetivo:

```text
Implementar o fluxo que prova valor no MVP.
```

Critério de aceite:

```text
- usuário executa ação principal;
- backend processa;
- dado é salvo;
- resultado é exibido.
```

---

## Bloco 6 — Administração

Objetivo:

```text
Criar painel mínimo de gestão.
```

Critério de aceite:

```text
- admin cria recurso;
- admin edita recurso;
- admin bloqueia ou remove recurso, se aplicável.
```

---

## Bloco 7 — Testes e validação

Objetivo:

```text
Garantir que o MVP não quebra nos fluxos principais.
```

Critério de aceite:

```text
- build passa;
- fluxo principal testado;
- permissões testadas;
- erros principais testados.
```

---

## Bloco 8 — Deploy

Objetivo:

```text
Colocar MVP em produção controlada.
```

Critério de aceite:

```text
- app sobe em produção;
- variáveis configuradas;
- banco persistente;
- logs acessíveis;
- domínio funcionando.
```

---

# 14. Tarefas executáveis

As tarefas devem ser pequenas.

## Formato padrão

```text
Tarefa:
Objetivo:
Arquivos prováveis:
Regras afetadas:
Critério de aceite:
Testes:
Risco:
```

## Tarefa 001

```text
Tarefa:
Objetivo:
Arquivos prováveis:
Regras afetadas:
Critério de aceite:
Testes:
Risco:
```

## Tarefa 002

```text
Tarefa:
Objetivo:
Arquivos prováveis:
Regras afetadas:
Critério de aceite:
Testes:
Risco:
```

## Tarefa 003

```text
Tarefa:
Objetivo:
Arquivos prováveis:
Regras afetadas:
Critério de aceite:
Testes:
Risco:
```

---

# 15. Critérios de pronto do MVP

O MVP só está pronto quando:

```text
[ ] fluxo principal funciona do início ao fim
[ ] dados são salvos corretamente
[ ] usuários acessam apenas o que devem acessar
[ ] erros principais são tratados
[ ] build passa
[ ] deploy funciona
[ ] documentação mínima existe
[ ] não há segredo no repositório
[ ] não há dado real versionado
[ ] existe plano de backup
```

---

# 16. Perguntas obrigatórias antes de programar

Antes de implementar, responder:

```text
1. Quem é o usuário principal?
2. Qual é a ação principal do sistema?
3. Qual dado é criado primeiro?
4. Qual dado é mais sensível?
5. Quem pode ver esse dado?
6. Quem pode alterar esse dado?
7. O que acontece se o usuário tentar burlar a URL?
8. O que acontece se o backend receber dados inválidos?
9. Qual é o menor fluxo que prova valor?
10. O que ficará explicitamente fora do MVP?
```

---

# 17. Prompt padrão para pedir implementação à IA

Use este modelo:

```text
Estou trabalhando no projeto [NOME].

Leia o planejamento inicial e considere as regras de negócio, arquitetura, segurança, banco, APIs e testes.

Quero implementar apenas o bloco [NÚMERO/NOME].

Antes de gerar código:
1. diga quais arquivos serão alterados;
2. diga quais regras são afetadas;
3. diga os riscos;
4. proponha o menor patch seguro;
5. diga como testar.

Depois gere apenas o código necessário para este bloco.
Não implemente blocos futuros.
Não altere arquitetura sem justificar.
```

---

# 18. Decisão final antes do código

Só começar a programar quando estiver claro:

```text
[ ] problema
[ ] público
[ ] MVP
[ ] papéis
[ ] blocos
[ ] dados
[ ] telas
[ ] APIs
[ ] segurança
[ ] tarefas
[ ] critérios de aceite
```

---

# 19. Comandos iniciais do projeto

Preencha os comandos quando o projeto for iniciado.

## Instalação

```bash
# preencher
```

## Desenvolvimento local

```bash
# preencher
```

## Banco de dados

```bash
# preencher
```

## Build

```bash
# preencher
```

## Deploy

```bash
# preencher
```

---

# 20. Histórico de decisões

Registre decisões importantes para não rediscutir tudo depois.

| Data | Decisão | Motivo | Impacto |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |

---

# 21. Notas soltas

Use este espaço para ideias que ainda não viraram decisão.

```text

```
