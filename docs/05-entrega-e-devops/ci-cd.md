# CI/CD

## Por que isso importa

Imagine publicar uma versão nova rodando os testes manualmente, copiando arquivos por FTP e lembrando "de cabeça" quais passos seguir. Funciona enquanto alguém lembra de tudo — até o dia em que alguém esquece de rodar os testes, ou esquece um passo, e um bug que seria pego em segundos vai direto para produção. CI/CD existe para tirar esse processo da memória das pessoas e colocar numa máquina que repete os mesmos passos, sempre, sem pular nada.

## O que é, na prática

CI/CD é a automação das etapas entre "terminei de escrever o código" e "o código está rodando em produção".

- **CI (integração contínua)**: toda vez que alguém envia código, uma máquina roda automaticamente os testes, o lint e o build, avisando rápido se algo quebrou.
- **CD (entrega ou deploy contínuo)**: a parte de publicar essa versão — entrega contínua deixa a versão pronta para publicar com um clique; deploy contínuo publica automaticamente depois que tudo passou.

A ideia central é a mesma nos dois: trocar "alguém lembrou de fazer isso" por "isso sempre acontece, na mesma ordem, sem depender de memória".

---

## Exemplo

Sem CI/CD, o fluxo de quem está publicando costuma ser assim, manualmente, toda vez:

```txt
1. roda os testes na sua máquina (se lembrar)
2. roda o build na sua máquina
3. copia os arquivos para o servidor
4. espera e confere se subiu certo
```

Cada passo depende de alguém lembrar de fazer — e fazer na ordem certa. Com CI/CD, o mesmo fluxo é descrito uma vez, num arquivo de configuração do pipeline, e a partir daí roda sozinho a cada envio de código:

```txt
push do código →
  instala dependências →
  roda lint →
  roda testes →
  roda build →
  (se tudo passou) faz o deploy
```

Se o teste falhar no passo 3, o pipeline para ali e avisa. O código com problema nunca chega ao deploy — não porque alguém percebeu, mas porque a máquina não deixou passar.

---

## O que automatizar

```txt
instalação de dependências
lint
testes
build
verificação de tipos
auditoria básica de dependências
deploy
```

---

## Benefícios

- reduz erro manual — a máquina não "esquece" um passo;
- detecta quebra cedo, antes de chegar em produção;
- melhora a confiança no deploy — se o pipeline passou, há uma garantia mínima de qualidade;
- cria histórico de entregas — fica registrado o que foi publicado e quando;
- facilita rollback e diagnóstico, porque cada deploy é rastreável.

---

## Erros comuns de quem está aprendendo

```txt
configurar o pipeline para rodar testes, mas não bloquear o deploy
  quando eles falham — nesse caso o pipeline existe, mas não
  protege nada;
deixar variável de ambiente de produção configurada só na máquina
  local de alguém, em vez de no ambiente onde o pipeline roda;
tratar o pipeline como "configurar uma vez e esquecer" — ele
  também precisa de manutenção quando o projeto muda (nova
  dependência, novo passo de build);
achar que ter CI/CD substitui revisão de código ou teste manual
  em casos sensíveis — o pipeline automatiza o que já existe,
  não inventa verificação que ninguém escreveu.
```

---

## Checklist

- [ ] Existe pipeline de verificação?
- [ ] O build roda automaticamente?
- [ ] Testes rodam automaticamente?
- [ ] Deploy exige aprovação quando necessário?
- [ ] Falhas bloqueiam publicação?
- [ ] Variáveis de ambiente estão configuradas no ambiente correto?

---

## Para praticar

Se seu projeto ainda não tem pipeline automatizado, escolha a etapa mais simples (rodar os testes a cada push) e configure só ela primeiro. Se já existe um pipeline:

1. Liste, em ordem, o que ele faz hoje.
2. Verifique se uma falha de teste realmente impede o deploy de continuar (force um teste a falhar de propósito, num branch separado, e observe).
3. Identifique se falta alguma etapa da lista de "o que automatizar" acima.

---

## Ver também / próxima aula

[deploy-rollback.md](deploy-rollback.md) (próxima aula) — o que o pipeline de CD entrega no final, e como reverter se algo passar pelo pipeline e ainda assim der problema. Ver também: [supply-chain-security.md](../02-seguranca-appsec/supply-chain-security.md) (auditoria de dependências, SBOM, assinatura de build).
