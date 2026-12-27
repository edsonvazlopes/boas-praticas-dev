# Auditoria Técnica

Procedimento padrão para auditar um sistema — antes de publicação, antes de refatoração relevante, ou periodicamente para saber se o processo de desenvolvimento continua saudável. Vale para uma landing page recém-criada e para um sistema do tamanho de Sharepay ou Nicho; a diferença entre os dois é a **profundidade** de cada etapa, não o procedimento.

A IA deve atuar como auditora técnica, não como geradora automática de alterações. Toda recomendação deve ser justificada, classificada por severidade e, quando possível, acompanhada de evidência no código.

> Importante: a saída desta auditoria (inventário, achados, plano de correção) é gerada **dentro do projeto auditado**, na pasta `docs/auditoria/` desse projeto — não neste repositório. Este documento é o método; o resultado de cada auditoria vive junto do sistema que foi auditado.

---

## Princípios da auditoria

1. Não alterar código sem antes apresentar diagnóstico.
2. Não refatorar por gosto pessoal — toda mudança estrutural se apoia em [clean-code.md](../03-codigo-limpo-e-design/clean-code.md), [solid.md](../03-codigo-limpo-e-design/solid.md) ou [dry-kiss-yagni.md](../03-codigo-limpo-e-design/dry-kiss-yagni.md), não em preferência.
3. Priorizar segurança, clareza, simplicidade e manutenção, nessa ordem quando houver conflito.
4. Identificar código morto, duplicação, acoplamento excessivo e responsabilidades misturadas (ver [coesao-acoplamento.md](../03-codigo-limpo-e-design/coesao-acoplamento.md)).
5. Verificar se o comportamento atual do sistema está preservado — uma auditoria não é licença para quebrar produção.
6. Evitar mudanças grandes sem divisão em etapas menores.
7. Toda recomendação deve indicar impacto, risco e esforço estimado.
8. O sistema deve permanecer executável após cada etapa de correção.
9. A auditoria deve gerar documentação reutilizável por outra pessoa ou outra IA, sem depender do histórico da conversa.
10. Nenhuma informação sensível deve ser exposta em logs, commits ou arquivos de configuração gerados durante a auditoria.

---

## Etapa 0 — Calibrar o rigor

Antes de auditar qualquer coisa, classifique o sistema em [02-niveis-de-rigor-por-projeto.md](../00-fundamentos/02-niveis-de-rigor-por-projeto.md): Nível 1 (site/landing), Nível 2 (sistema com usuários) ou Nível 3 (sistema crítico — pagamento, dados sensíveis em escala, multiusuário).

O nível decide:

```txt
quais das etapas abaixo se aplicam com profundidade total;
quais se aplicam de forma resumida;
quais podem ser puladas com justificativa explícita no relatório.
```

Pular uma etapa sem justificar é achado de auditoria por si só.

---

## Etapa 1 — Inventário do sistema

Mapear, antes de avaliar qualidade ou propor mudanças:

```txt
stack utilizada e versão das principais tecnologias;
estrutura de pastas e principais módulos;
rotas públicas e privadas, endpoints de API;
entidades de banco e integrações externas;
comandos disponíveis, arquivos críticos, pontos de entrada do sistema.
```

Gerar `docs/auditoria/inventario-sistema.md` no projeto auditado, respondendo: o que o sistema faz, quais são os fluxos principais, quais dados são sensíveis, quais partes são críticas para segurança e para negócio, o que precisa funcionar obrigatoriamente antes do deploy.

---

## Etapa 2 — Auditoria estrutural e de código

Avaliar a organização do projeto e a qualidade do código contra os documentos canônicos do repositório, em vez de critério ad-hoc:

```txt
arquitetura e separação de camadas       → 01-arquitetura-e-dados/checklist-arquitetura.md
SOLID                                     → 03-codigo-limpo-e-design/solid.md
clean code, nomes, funções grandes       → 03-codigo-limpo-e-design/clean-code.md
DRY / KISS / YAGNI                        → 03-codigo-limpo-e-design/dry-kiss-yagni.md
coesão e acoplamento                      → 03-codigo-limpo-e-design/coesao-acoplamento.md
dependência em excesso ou mal entendida   → 03-codigo-limpo-e-design/consciencia-de-abstracao.md
```

Classificar todo problema encontrado como:

```txt
[CRÍTICO] impede funcionamento ou gera risco grave
[ALTO] compromete segurança, dados ou manutenção
[MÉDIO] prejudica clareza, evolução ou confiabilidade
[BAIXO] melhoria estética, padronização ou limpeza
```

---

## Etapa 3 — Auditoria arquivo por arquivo e função por função

Para cada arquivo e função relevante (services, handlers, actions, componentes), avaliar finalidade, uso real, responsabilidade única, tratamento de erro, nomes, e oportunidade de extração/divisão/teste — critérios detalhados em [solid.md](../03-codigo-limpo-e-design/solid.md) (S de Single Responsibility) e [clean-code.md](../03-codigo-limpo-e-design/clean-code.md).

Formato de saída por arquivo:

```md
## Arquivo: caminho/do/arquivo

### Função no sistema
Descrever em poucas linhas.

### Problemas encontrados
- [severidade] problema encontrado.

### Riscos
Explicar impacto técnico ou de segurança.

### Recomendação
Explicar o que fazer.

### Pode alterar agora?
- Sim, com baixo risco.
- Sim, mas exige teste.
- Não recomendado sem entender fluxo relacionado.
```

---

## Etapa 4 — Auditoria endpoint por endpoint

Para cada endpoint, rota server-side ou action:

```md
## Endpoint: [método] [rota]

### Finalidade / Entrada esperada / Saída esperada

### Autenticação
Exige usuário autenticado? Ver autenticacao-autorizacao.md.

### Autorização
Quem pode acessar? Há verificação de dono do recurso?

### Validação e segurança
Usar 02-seguranca-appsec/checklist-appsec.md como referência:
acesso indevido a dados de outro usuário, enumeração de IDs,
exposição de campos sensíveis, ausência de rate limit, mensagens
de erro detalhadas demais, falta de transação em operação crítica.

### Achados / Recomendações
```

Regra obrigatória: nunca confiar apenas no frontend. Toda regra crítica deve estar validada no servidor (ver [secure-by-design.md](../02-seguranca-appsec/secure-by-design.md)).

---

## Etapa 5 — Auditoria de segurança

Usar como checklist canônico [checklist-appsec.md](../02-seguranca-appsec/checklist-appsec.md), [autenticacao-autorizacao.md](../02-seguranca-appsec/autenticacao-autorizacao.md), [gestao-de-segredos.md](../02-seguranca-appsec/gestao-de-segredos.md), [owasp-basico.md](../02-seguranca-appsec/owasp-basico.md) e [privacidade-lgpd.md](../02-seguranca-appsec/privacidade-lgpd.md) quando houver dado pessoal. Cobre autenticação, autorização, entrada de dados, dados sensíveis, banco de dados e logs/auditoria — não repetir aqui o que já está descrito nesses documentos.

---

## Etapa 6 — Auditoria de dependências e supply chain

Usar [supply-chain-security.md](../02-seguranca-appsec/supply-chain-security.md) e [consciencia-de-abstracao.md](../03-codigo-limpo-e-design/consciencia-de-abstracao.md): dependências não utilizadas, bibliotecas abandonadas, versões vulneráveis, lockfile respeitado, SBOM quando aplicável (Nível 3). Recomendar remover, atualizar, substituir ou manter com justificativa.

---

## Etapa 7 — Auditoria de frontend

Componentes duplicados, estado desnecessariamente complexo, regra crítica implementada só no client, formulário sem validação adequada, lógica de negócio dentro de componente visual. Ver [coesao-acoplamento.md](../03-codigo-limpo-e-design/coesao-acoplamento.md) e, para acessibilidade/responsividade, [acessibilidade-ux-responsividade.md](../06-publicacao-seo-performance/acessibilidade-ux-responsividade.md).

---

## Etapa 8 — Auditoria de banco de dados

Nomes, tipos, campos obrigatórios, chaves estrangeiras, índices, integridade referencial, migrations antigas, dados órfãos, necessidade de histórico/trilha de auditoria — ver [modelagem-de-dados.md](../01-arquitetura-e-dados/modelagem-de-dados.md).

---

## Etapa 9 — Auditoria de qualidade e testes

```txt
pirâmide de testes        → 04-qualidade-e-testes/piramide-de-testes.md
TDD em regra crítica       → 04-qualidade-e-testes/tdd.md
shift left (Nível 2/3)     → 04-qualidade-e-testes/shift-left.md
testabilidade               → 04-qualidade-e-testes/testabilidade.md
contrato/resiliência (integrações externas) → 04-qualidade-e-testes/testes-contrato-resiliencia.md
```

---

## Etapa 10 — Auditoria de produção (pré-deploy)

Usar [checklist-pre-deploy.md](../05-entrega-e-devops/checklist-pre-deploy.md) como referência única — não duplicar a lista aqui. Adicionar, para Nível 3: [infraestrutura-como-codigo.md](../07-operacao-e-backup/infraestrutura-como-codigo.md) e [metricas-dora.md](../05-entrega-e-devops/metricas-dora.md).

---

## Formato dos achados

```md
## ACHADO-[número] — Título curto

**Severidade:** CRÍTICO | ALTO | MÉDIO | BAIXO
**Categoria:** Segurança | Código morto | Refatoração | Banco | API | Frontend | Deploy | Documentação
**Arquivo/Local:** caminho ou endpoint
**Evidência:** trecho, comportamento ou explicação objetiva
**Problema:** descrição do problema
**Risco:** impacto se não corrigir
**Recomendação:** ação proposta
**Esforço estimado:** baixo | médio | alto
**Prioridade:** agora | antes do deploy | pós-deploy
**Status:** aberto | em correção | corrigido | aceito como risco
```

---

## Ordem de prioridade

```txt
1. falhas de segurança
2. bugs funcionais
3. risco de perda ou exposição de dados
4. erro de autenticação/autorização
5. problemas que impedem deploy
6. código morto
7. duplicação
8. refatorações estruturais
9. melhoria de performance
10. melhoria estética ou padronização
```

---

## Release Gate

O sistema só deve ser considerado pronto para ir ao ar quando, no nível de rigor calibrado na Etapa 0:

```txt
não houver achados críticos abertos;
não houver achados altos sem justificativa;
autenticação e autorização estiverem revisadas (Nível 2/3);
endpoints principais estiverem mapeados;
dados sensíveis estiverem protegidos;
build, testes e migrations estiverem funcionando;
variáveis de ambiente estiverem documentadas;
backup estiver definido (Nível 2/3);
README estiver atualizado;
houver plano para correções pendentes.
```

---

## Comando padrão para a IA

```txt
Leia o projeto como auditor técnico. Siga
C:\Dev\_suporte\_boas-praticas-dev-alunos\docs\09-auditoria\auditoria-tecnica.md.
Primeiro classifique o nível de criticidade do projeto (Etapa 0).
Não altere código inicialmente.
Gere inventário, mapa de riscos, matriz de endpoints e lista de achados.
Depois proponha um plano de correção em etapas pequenas, priorizando
segurança, funcionamento e preparo para produção, proporcional ao nível
calibrado.
```

---

## Resultado esperado da auditoria

Gerar, no projeto auditado:

```txt
docs/auditoria/inventario-sistema.md
docs/auditoria/matriz-endpoints.md
docs/auditoria/achados.md
docs/auditoria/plano-refatoracao.md
docs/auditoria/release-gate.md
```

Cada documento deve ser claro o suficiente para que outra pessoa ou outra IA consiga continuar a revisão sem depender do histórico da conversa.
