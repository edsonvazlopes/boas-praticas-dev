# Infraestrutura como Código (IaC) e GitOps

## Por que isso importa

Imagine que o servidor de produção foi configurado clicando em botões no painel de um provedor de nuvem, ao longo de meses, por pessoas diferentes. Ninguém tem o passo a passo completo de como recriar esse ambiente do zero. Um dia o servidor precisa ser recriado (falha, migração, novo ambiente de testes) — e a única forma de fazer isso é alguém tentar lembrar, ou adivinhar, o que foi clicado lá atrás. Infraestrutura como código existe para que a configuração da infraestrutura nunca dependa só da memória de alguém.

## O que é, na prática

Infraestrutura como código (IaC) trata a configuração de servidores, bancos, redes e demais recursos do mesmo jeito que se trata código de aplicação: escrita em arquivo, versionada no Git, revisada por outra pessoa antes de aplicar, e aplicada por um processo automatizado — não por alguém clicando manualmente no console do provedor.

```txt
Terraform, Pulumi, CloudFormation, wrangler.jsonc
ambientes declarados em arquivo, não criados manualmente
state versionado e com lock (evita aplicação concorrente)
revisão de mudança de infra como revisão de código (plan antes de apply)
```

---

## Exemplo

Sem IaC, criar um novo ambiente de homologação, idêntico ao de produção, depende de alguém repetir manualmente (e de memória) cada clique feito originalmente:

```txt
1. abrir o painel do provedor
2. criar o servidor com as mesmas configurações de produção
   (na esperança de lembrar todas elas)
3. configurar rede, banco, variáveis — um item por vez
4. esperar que nada tenha sido esquecido
```

Com IaC, o mesmo ambiente é descrito em arquivo, e recriá-lo é rodar um comando:

```txt
# arquivo declara: servidor, banco, rede, regras de acesso
terraform plan   # mostra o que vai mudar, antes de aplicar
terraform apply  # aplica de fato
```

Criar um ambiente novo, idêntico, é aplicar o mesmo arquivo com um parâmetro diferente (ex.: `ambiente = staging`) — não é repetir cliques de memória.

---

## GitOps

GitOps é a prática de usar o repositório Git como única fonte da verdade para o estado desejado da infraestrutura — uma ferramenta automatizada aplica o que está no repositório, em vez de alguém rodar comandos manualmente a partir da própria máquina.

```txt
mudança de infra = pull request
merge no branch principal = trigger de aplicação automática
estado real é comparado ao declarado (drift detection)
```

"Drift" é quando o estado real do servidor diverge do que está declarado no código — por exemplo, alguém alterou manualmente uma configuração direto no painel, sem passar pelo código. GitOps detecta e corrige esse tipo de divergência.

---

## Práticas

- nunca alterar um recurso de produção fora do código declarado (evita drift entre o real e o documentado);
- rodar `plan`/dry-run antes de `apply`, revisado por outra pessoa quando a mudança é sensível;
- manter o state remoto e com lock, nunca local e sem trava de concorrência (duas pessoas aplicando ao mesmo tempo pode corromper o estado);
- segredos não ficam em texto plano no código de infra — eles referenciam um cofre de segredos (ver [gestao-de-segredos.md](../02-seguranca-appsec/gestao-de-segredos.md));
- ambientes (dev/staging/produção) usam o mesmo código de infra com parâmetros diferentes, não código duplicado e divergente entre eles.

---

## Erros comuns de quem está aprendendo

```txt
fazer uma alteração manual "rápida" direto no painel do provedor,
  "só essa vez", e nunca refletir essa mudança no código — isso
  cria drift, e da próxima vez que o código for aplicado, a
  mudança manual pode ser revertida sem ninguém entender por quê;
guardar o state localmente, na própria máquina, sem lock — duas
  pessoas aplicando mudanças ao mesmo tempo podem corromper o
  estado da infraestrutura;
colocar segredo (senha, chave de API) em texto plano dentro do
  arquivo de infraestrutura versionado no Git;
duplicar o arquivo de infra para cada ambiente (um para dev, outro
  para produção, copiados e colados) em vez de parametrizar o
  mesmo arquivo — os dois acabam divergindo silenciosamente com
  o tempo.
```

---

## Checklist

- [ ] A infraestrutura está declarada em código, versionado em Git?
- [ ] Existe revisão (plan/dry-run) antes de aplicar mudança em produção?
- [ ] O state é remoto e tem lock contra aplicação concorrente?
- [ ] Produção não foi alterada manualmente fora do código (sem drift não documentado)?
- [ ] Segredos de infra não estão em texto plano no repositório?

---

## Para praticar

Se o seu projeto ainda configura infraestrutura manualmente (painel do provedor), escolha o recurso mais simples que existe hoje (um bucket, uma variável de ambiente, um domínio) e escreva a configuração dele em um arquivo de IaC (Terraform, Pulumi, ou o equivalente da sua plataforma). Não precisa migrar tudo de uma vez — o objetivo é sentir a diferença entre "configuração que existe só na cabeça de alguém" e "configuração que existe em arquivo".

---

## Ver também / próxima aula

[checklist-operacao.md](checklist-operacao.md) — este capítulo de IaC sustenta diretamente o item "infraestrutura" desse checklist (DNS documentado, custos conhecidos, ambiente reproduzível).
