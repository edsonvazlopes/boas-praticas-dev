# Supply Chain Security

## Por que isso importa

Em 2024, alguém passou anos contribuindo de boa-fé com o projeto xz-utils — uma biblioteca de compressão usada por boa parte da internet — até ganhar confiança suficiente para inserir, discretamente, um backdoor que daria acesso remoto a milhões de servidores. Foi descoberto por acaso, por um engenheiro que notou um login SSH mais lento que o normal. Antes disso, o caso SolarWinds mostrou o mesmo padrão em outra escala: comprometer a ferramenta de build, e o malware se espalha automaticamente para todo cliente que confiava naquele software. Em nenhum dos dois casos o código da própria empresa atacada estava errado — o problema veio de uma dependência em que todo mundo confiava sem verificar.

Supply chain security é reconhecer que seu sistema não é só o código que você escreve. É também toda dependência, toda ferramenta de build e todo pipeline de CI/CD que participam de transformar seu código em algo rodando em produção. Cada um desses elos pode ser o ponto fraco.

---

## O que entra nesse cuidado

```txt
dependências diretas e transitivas
integridade do lockfile
proveniência do build (de onde veio o artefato)
assinatura de pacotes e imagens
permissões do CI/CD
tokens e credenciais usados no pipeline
```

"Dependência transitiva" é a dependência da sua dependência — aquela biblioteca que você nunca instalou diretamente, mas que entrou no projeto porque outra biblioteca precisa dela. A maior parte do código que roda num projeto moderno vem desse tipo de dependência indireta, não do código escrito pelo time.

---

## Práticas

- lockfile sempre commitado e respeitado (`npm ci`, não `npm install`) — `npm ci` instala exatamente as versões que foram testadas, sem margem para uma versão nova e não testada entrar sozinha;
- auditoria automática de vulnerabilidades conhecidas (Dependabot, Snyk, `npm audit`) rodando no CI, não só de vez em quando localmente;
- gerar SBOM (Software Bill of Materials — um inventário de tudo que compõe o build) para saber exatamente o que está em produção;
- assinar artefatos de build (imagens de container, releases) e verificar a assinatura antes do deploy;
- restringir permissões de tokens do CI/CD ao mínimo necessário — um token que só precisa ler não deveria poder escrever ou publicar;
- revisar pull requests que adicionam novas dependências com a mesma atenção que se dá a código próprio;
- fixar versão sem range automático (`^`/`~`) em dependências críticas, quando o risco de uma atualização silenciosa e não revisada for relevante.

---

## Exemplo

Ruim — o time roda `npm install` no CI, atualiza dependências quando o lockfile já não bate, e nunca audita vulnerabilidade conhecida:

```txt
CI: npm install && npm run build
(instala a versão "mais recente compatível" a cada execução,
 não necessariamente a que foi testada)
```

Esse pipeline pode instalar, sem ninguém perceber, uma versão de dependência publicada horas atrás — inclusive uma versão comprometida, caso a conta de quem mantém aquele pacote tenha sido invadida.

Melhor — o CI instala exatamente o que o lockfile especifica e audita antes de seguir:

```txt
CI: npm ci && npm audit --audit-level=high && npm run build
(instala exatamente as versões do lockfile testado,
 falha o pipeline se houver vulnerabilidade conhecida grave)
```

A diferença é pequena no comando, mas grande no resultado: o build deixa de confiar ciegamente em "o que estiver disponível agora" e passa a confiar só no que já foi verificado.

---

## Erros comuns de quem está aprendendo

```txt
usar npm install no CI/CD em vez de npm ci — abre espaço para versão
  não testada entrar silenciosamente no build de produção;
nunca rodar auditoria de vulnerabilidade, ou rodar só manualmente
  de vez em quando, em vez de automatizar no pipeline;
aceitar pull request que adiciona dependência nova sem entender o
  que ela faz ou quem a mantém;
dar ao token de CI/CD permissão de administrador "porque é mais simples",
  quando ele só precisaria de permissão para ler ou publicar um artefato;
achar que "biblioteca popular = segura" — popularidade não é garantia,
  é só um fator de risco mais baixo, não ausência de risco.
```

---

## Checklist

- [ ] Lockfile está commitado e é respeitado no CI.
- [ ] Há auditoria automática de vulnerabilidades no pipeline.
- [ ] SBOM é gerado para builds de produção, quando aplicável.
- [ ] Artefatos de build/release são assinados e verificados.
- [ ] Tokens de CI/CD têm permissão mínima necessária.
- [ ] Novas dependências passam por revisão antes de merge.

---

## Para praticar

No seu projeto:

1. Confirme se o CI usa `npm ci` (ou equivalente da sua stack) em vez de `npm install`.
2. Rode a auditoria de vulnerabilidades da sua stack (`npm audit`, por exemplo) e veja se algo aparece.
3. Olhe as permissões do token usado no pipeline de CI/CD — ele tem mais acesso do que precisa para a tarefa que executa?

---

## Ver também / próxima aula

[checklist-appsec.md](checklist-appsec.md) — aplique o checklist geral de AppSec no seu projeto, agora cobrindo também segredos e cadeia de dependências. Ver também: [gestao-de-segredos.md](gestao-de-segredos.md).

Referência: SLSA (Supply-chain Levels for Software Artifacts).
