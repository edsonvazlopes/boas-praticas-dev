# Guia de Desenvolvimento de Sistemas

Repositório pessoal de boas práticas e padrões de mercado para desenvolvimento de software: do planejamento (arquitetura, stack, segurança) até a publicação e operação em produção.

Não é um framework nem um curso. É uma base de consulta para não esquecer o que importa em cada etapa de um projeto.

---

## Como usar

Existem dois pontos de entrada, dependendo do que você está fazendo:

### Começar um projeto novo

1. Classifique o projeto em [`docs/00-fundamentos/02-niveis-de-rigor-por-projeto.md`](docs/00-fundamentos/02-niveis-de-rigor-por-projeto.md) — landing page, sistema com usuários ou sistema crítico exigem rigor diferente em cada pilar abaixo.
2. Siga [`docs/00-fundamentos/pilares-para-comecar-um-projeto.md`](docs/00-fundamentos/pilares-para-comecar-um-projeto.md) — mapa dos 14 pilares, com link para o detalhe de cada um. Use [`docs/00-fundamentos/03-planejando-seu-projeto.md`](docs/00-fundamentos/03-planejando-seu-projeto.md) como template guiado para o planejamento inicial.
3. Durante o desenvolvimento, consulte a pasta do tema conforme a necessidade (arquitetura, segurança, código, testes, devops...).
4. Antes de publicar, rode o [`checklist de SEO, performance e publicação`](docs/06-publicacao-seo-performance/checklist-seo-performance-publicacao.md).
5. Para começar um projeto novo, copie os modelos de [`templates/`](templates/).

### Auditar um projeto existente

Aponte a IA (ou siga você mesmo) para [`docs/09-auditoria/auditoria-tecnica.md`](docs/09-auditoria/auditoria-tecnica.md) — procedimento padrão para auditar qualidade, arquitetura, segurança, banco, APIs, dependências e preparo para produção, em qualquer estágio do projeto. Também depende da classificação em [`02-niveis-de-rigor-por-projeto.md`](docs/00-fundamentos/02-niveis-de-rigor-por-projeto.md) para calibrar a profundidade de cada etapa.

---

## Estrutura

```txt
docs/
├── 00-fundamentos/                  pilares do projeto e documentação
├── 01-arquitetura-e-dados/            arquitetura, ADR, DDD, dados
├── 02-seguranca-appsec/             AppSec, OWASP, privacidade/LGPD
├── 03-codigo-limpo-e-design/         clean code, SOLID, DRY/KISS/YAGNI
├── 04-qualidade-e-testes/             pirâmide de testes, testabilidade, code review
├── 05-entrega-e-devops/               git, CI/CD, ambientes, deploy/rollback
├── 06-publicacao-seo-performance/   SEO, performance, acessibilidade, UX
├── 07-operacao-e-backup/     health check, logs, métricas
├── 08-ia-no-desenvolvimento/        uso responsável de IA, contexto de IA no projeto
└── 09-auditoria/                    auditoria técnica de sistema existente

templates/                           modelos copy-paste para projetos novos
```

A ordem das pastas segue o ciclo de vida de um projeto: decisões de arquitetura e segurança vêm antes de código, testes, entrega e publicação. A pasta `09-auditoria/` é a exceção — não é uma etapa do ciclo de vida, é o procedimento que se aplica a qualquer etapa quando o objetivo é revisar, não construir.

---

## O que este repositório não é

Não é uma regra única para todo projeto, nem substitui análise técnica do caso concreto. Cada projeto tem escala, risco e contexto próprios — os documentos aqui são ponto de partida, não lei.

---

## Ideia central

```txt
Desenvolver bem não é apenas fazer funcionar.
É planejar, construir, proteger, testar, publicar, documentar e manter.
```
