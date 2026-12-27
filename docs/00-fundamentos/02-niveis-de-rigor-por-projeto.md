# Níveis de Criticidade

Nenhum checklist deste repositório é "tamanho único". Uma landing page institucional e um sistema com pagamento e dados sensíveis em escala não exigem o mesmo rigor — exigir o mesmo rigor dos dois é tão errado quanto não exigir rigor nenhum do segundo.

Este documento é a régua de proporcionalidade usada tanto para **começar** um projeto ([pilares-para-comecar-um-projeto.md](pilares-para-comecar-um-projeto.md)) quanto para **auditar** um já existente ([09-auditoria/auditoria-tecnica.md](../09-auditoria/auditoria-tecnica.md)). Antes de aplicar qualquer checklist do repositório, classifique o projeto em um dos três níveis abaixo.

---

## Nível 1 — Site institucional / landing page

```txt
Sem login, sem dado pessoal além de formulário de contato,
sem pagamento, sem dado de terceiro armazenado.
Exemplos: site institucional, landing page de produto, portfólio, blog estático.
```

Mínimo obrigatório:

- Arquitetura: estrutura de pastas com lógica, sem necessidade de camadas (ver [checklist-arquitetura.md](../01-arquitetura-e-dados/checklist-arquitetura.md), seção "Escopo" e "Estrutura").
- AppSec: segredos fora do Git, HTTPS, formulário com validação básica (ver [checklist-appsec.md](../02-seguranca-appsec/checklist-appsec.md), seções "Segredos" e "Operação").
- Privacidade: se houver formulário, política de privacidade mínima (ver [privacidade-lgpd.md](../02-seguranca-appsec/privacidade-lgpd.md)).
- Qualidade: build sem erro, teste manual do fluxo principal (ver [checklist-qualidade.md](../04-qualidade-e-testes/checklist-qualidade.md)).
- SEO/Performance: obrigatório por natureza do produto (ver [checklist-seo-performance-publicacao.md](../06-publicacao-seo-performance/checklist-seo-performance-publicacao.md)).

Não exigir: testes automatizados extensos, ADRs, IaC, métricas DORA, auditoria de supply chain.

---

## Nível 2 — Sistema com usuários

```txt
Login, papéis de usuário, CRUD de dados pessoais, sem manipular dinheiro
de terceiro. Exemplos: SaaS interno, ferramenta de gestão, comunidade,
sistema de conteúdo com áreas restritas.
```

Mínimo obrigatório: tudo do Nível 1, mais:

- Arquitetura: camadas definidas, ADR para decisões estruturais relevantes (ver [adr-decisoes-arquiteturais.md](../01-arquitetura-e-dados/adr-decisoes-arquiteturais.md)).
- AppSec: checklist completo — autenticação, autorização no servidor, validação de entrada (ver [checklist-appsec.md](../02-seguranca-appsec/checklist-appsec.md) e [autenticacao-autorizacao.md](../02-seguranca-appsec/autenticacao-autorizacao.md)).
- Dados: backup definido, modelagem com integridade referencial (ver [modelagem-de-dados.md](../01-arquitetura-e-dados/modelagem-de-dados.md)).
- Qualidade: pirâmide de testes com unitários cobrindo regra de negócio (ver [piramide-de-testes.md](../04-qualidade-e-testes/piramide-de-testes.md)).
- DevOps: CI rodando lint/teste/build a cada PR (ver [ci-cd.md](../05-entrega-e-devops/ci-cd.md)).
- Operação: logs e health check mínimos (ver [health-check.md](../07-operacao-e-backup/health-check.md)).

---

## Nível 3 — Sistema crítico

```txt
Pagamento, dados sensíveis em escala, multiusuário/multi-tenant,
ou dado cuja perda/exposição causa dano financeiro ou legal relevante.
Exemplos: Sharepay, Nicho.
```

Mínimo obrigatório: tudo do Nível 2, mais:

- Arquitetura: arquitetura limpa/hexagonal explícita, DDD onde o domínio justificar (ver [arquitetura-limpa.md](../01-arquitetura-e-dados/arquitetura-limpa.md), [arquitetura-hexagonal.md](../01-arquitetura-e-dados/arquitetura-hexagonal.md), [ddd.md](../01-arquitetura-e-dados/ddd.md)).
- AppSec: secure by design desde a concepção, gestão de segredos formal, supply chain (ver [secure-by-design.md](../02-seguranca-appsec/secure-by-design.md), [gestao-de-segredos.md](../02-seguranca-appsec/gestao-de-segredos.md), [supply-chain-security.md](../02-seguranca-appsec/supply-chain-security.md)).
- Qualidade: shift left obrigatório, TDD em regra de negócio crítica, testes de contrato/resiliência em integrações externas (ver [shift-left.md](../04-qualidade-e-testes/shift-left.md), [tdd.md](../04-qualidade-e-testes/tdd.md), [testes-contrato-resiliencia.md](../04-qualidade-e-testes/testes-contrato-resiliencia.md)).
- DevOps: entrega progressiva (feature flag/canary), métricas DORA acompanhadas (ver [entrega-progressiva.md](../05-entrega-e-devops/entrega-progressiva.md), [metricas-dora.md](../05-entrega-e-devops/metricas-dora.md)).
- Operação: infraestrutura como código, observabilidade completa (ver [infraestrutura-como-codigo.md](../07-operacao-e-backup/infraestrutura-como-codigo.md), [logs-metricas-traces.md](../07-operacao-e-backup/logs-metricas-traces.md)).

---

## Como usar

```txt
1. Classifique o projeto em Nível 1, 2 ou 3 (na dúvida, classifique para cima).
2. Ao começar: siga o nível mínimo deste documento como piso, não como teto.
3. Ao auditar: use o nível para decidir a profundidade de cada etapa
   de docs/09-auditoria/auditoria-tecnica.md — não cobrar de uma landing
   page o que só se justifica num sistema crítico, e vice-versa.
4. O nível pode subir durante o projeto (ex.: site institucional que
   passa a vender produto). Reclassifique quando o escopo mudar.
```
