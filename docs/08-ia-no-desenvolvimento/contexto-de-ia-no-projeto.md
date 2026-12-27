# Contexto de IA no Projeto

Este documento é sobre **montar a infraestrutura** que ajuda um agente de IA a manter contexto entre sessões num projeto — diferente de [uso-responsavel-de-ia.md](uso-responsavel-de-ia.md), que trata do *comportamento* do agente durante o uso (supervisão, reversibilidade, AppSec de LLM). Aqui a pergunta é: que arquivos criar, e quando, para que qualquer IA que entre no projeto depois não precise redescobrir decisões já tomadas.

---

## O arquivo de instruções do projeto

Hoje o nome mais comum é `CLAUDE.md` (Claude Code) ou `AGENTS.md` (convenção mais genérica, usada por várias ferramentas). Independente do nome, ele deve responder o que um colaborador novo perguntaria no primeiro dia:

```txt
Qual é a stack e por quê?
Como rodar o projeto localmente (comandos reais, não genéricos)?
Como rodar lint, build, teste?
Onde estão as decisões arquiteturais importantes (ADRs)?
Quais convenções de código o projeto segue que não são óbvias pelo nome?
O que nunca deve ser feito (ex.: nunca commitar .env, nunca rodar
  migration direto em produção sem revisão)?
```

Se você mantém um repositório próprio de boas práticas (como este), referencie-o no arquivo de instruções do projeto, em vez de copiar o conteúdo:

```txt
Para decisões de arquitetura, segurança, testes e deploy, consultar
C:\Dev\_suporte\_boas-praticas-dev-alunos antes de sugerir uma abordagem nova.
```

Isso evita que cada projeto tenha uma cópia desatualizada das mesmas regras — o projeto aponta para a fonte, a fonte é atualizada num lugar só.

---

## Quando vale ter mais do que o arquivo de instruções

```txt
Nível 1 (landing page): CLAUDE.md/AGENTS.md básico já é suficiente.
Nível 2 (sistema com usuários): vale adicionar skills/slash commands para
  tarefas repetitivas do projeto (ex.: rodar a suíte de testes de um
  módulo, gerar um componente seguindo o padrão do projeto).
Nível 3 (sistema crítico): vale subagents especializados (ex.: um agente
  de revisão de segurança, um agente de migração de banco) e regras
  explícitas de quando uma ação exige confirmação humana antes de executar
  (ver "Boas práticas" em uso-responsavel-de-ia.md).
```

Não adicionar skills/subagents por padrão num projeto pequeno — é complexidade que precisa ser mantida e que só paga seu custo quando a tarefa que ela automatiza se repete.

---

## Manutenção

O arquivo de instruções do projeto fica obsoleto se não for tratado como código:

```txt
atualizar quando a stack muda, não só quando alguém lembra;
revisar no mesmo PR que muda um comando de build/deploy;
remover instrução que não vale mais — instrução desatualizada é pior
  que nenhuma instrução, porque é seguida com a mesma confiança.
```

---

## Checklist

- [ ] Existe um arquivo de instruções do projeto (`CLAUDE.md`/`AGENTS.md` ou equivalente)?
- [ ] Ele tem comandos reais do projeto, não genéricos?
- [ ] Ele referencia o repositório de boas práticas em vez de duplicar conteúdo, quando aplicável?
- [ ] Skills/subagents existem só onde a tarefa automatizada de fato se repete?
- [ ] O arquivo é atualizado quando stack/comandos mudam, no mesmo PR?

Ver também: [uso-responsavel-de-ia.md](uso-responsavel-de-ia.md), [04-documentacao-que-importa.md](../00-fundamentos/04-documentacao-que-importa.md).
