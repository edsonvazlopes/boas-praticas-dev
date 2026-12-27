# SOLID

## Por que isso importa

Já reparou como, em alguns projetos, uma mudança pequena — tipo "agora o envio de e-mail de boas-vindas precisa ser opcional" — acaba exigindo alterar um arquivo gigante que também cuida de validação, banco de dados e relatório? Isso costuma acontecer porque o código foi crescendo sem nenhuma régua de "onde cada responsabilidade deveria morar". Com o tempo, tudo fica emaranhado, e até uma mudança simples vira um risco.

SOLID é um conjunto de cinco princípios que dão essa régua. Eles não resolvem todos os problemas de arquitetura, mas ajudam a evitar classes gigantes, dependências confusas e código difícil de testar — exatamente o tipo de problema que torna mudanças pequenas em tarefas arriscadas.

---

## S - Single Responsibility Principle

Uma unidade de código deve ter um motivo principal para mudar.

Exemplo de violação:

```txt
Uma classe UsuarioService valida dados, salva no banco, envia e-mail e gera relatório.
```

Melhor:

```txt
UsuarioService coordena o caso de uso.
UsuarioRepository salva dados.
EmailService envia e-mail.
RelatorioUsuario gera relatório.
```

Checklist:

- [ ] A classe ou função tem uma responsabilidade clara?
- [ ] Ela muda por muitos motivos diferentes?
- [ ] Ela mistura regra de negócio com infraestrutura?

---

## O - Open/Closed Principle

O código deve estar aberto para extensão e fechado para modificação.

Isso significa que novas variações devem poder ser adicionadas sem quebrar código já validado.

Exemplo comum:

```txt
Trocar vários ifs por estratégias quando existem comportamentos intercambiáveis.
```

Use com cuidado: nem todo if precisa virar padrão de projeto.

---

## L - Liskov Substitution Principle

Uma implementação derivada deve poder substituir a base sem quebrar o comportamento esperado.

Violação típica:

```txt
Uma subclasse sobrescreve um método e passa a lançar erro em um caso que a classe base prometia suportar.
```

Checklist:

- [ ] A implementação respeita o contrato esperado?
- [ ] Quem usa a abstração precisa saber qual classe concreta está por trás?

---

## I - Interface Segregation Principle

Clientes não devem depender de métodos que não usam.

Prefira interfaces pequenas e específicas.

Ruim:

```txt
interface ImpressoraCompleta: imprimir, digitalizar, grampear, enviarFax
```

Melhor:

```txt
interface Impressora
interface Scanner
interface EnviadorDeFax
```

---

## D - Dependency Inversion Principle

Módulos de alto nível não devem depender diretamente de detalhes de baixo nível.

Regras de negócio devem depender de abstrações, não de detalhes como banco, framework ou API externa.

Exemplo:

```txt
CasoDeUso depende de UsuarioRepository.
PostgresUsuarioRepository implementa UsuarioRepository.
```

---

## Erros comuns de quem está aprendendo

```txt
tentar aplicar os cinco princípios de uma vez, num projeto pequeno,
  e acabar com mais arquivos e interfaces do que código de fato —
  SOLID serve para resolver problema real, não para ser aplicado
  por obrigação;
confundir "uma classe" com "um método" no Single Responsibility —
  o princípio é sobre um motivo de mudança, não sobre o número de
  linhas ou métodos;
criar uma interface para cada classe "por padrão", mesmo quando só
  existe uma implementação e nenhuma previsão real de outra —
  isso é Dependency Inversion aplicado sem necessidade (ver YAGNI em
  dry-kiss-yagni.md);
achar que Open/Closed proíbe editar código antigo — na prática,
  corrigir um bug ou ajustar uma regra existente é normal; o
  princípio é sobre não precisar reescrever o que já funciona só
  para adicionar uma variação nova.
```

---

## Checklist SOLID

- [ ] Cada módulo tem responsabilidade clara?
- [ ] Existem abstrações úteis onde há variação real?
- [ ] As abstrações não estão exageradas?
- [ ] Implementações respeitam contratos?
- [ ] Interfaces são pequenas?
- [ ] Regras de negócio não dependem diretamente de framework?

---

## Para praticar

Escolha uma classe ou módulo do seu projeto que você sabe que "faz muita coisa". Escreva, em uma lista, todos os motivos pelos quais esse código poderia precisar mudar (ex.: "se a regra de desconto mudar", "se o banco de dados mudar", "se o formato do e-mail mudar"). Se a lista tiver mais de um motivo claramente independente, isso é um sinal de violação do Single Responsibility — escolha um desses motivos e extraia para um módulo separado.

---

## Ver também / próxima aula

[checklist-qualidade.md](../04-qualidade-e-testes/checklist-qualidade.md) (próxima aula) — depois de organizar responsabilidades e dependências, o próximo passo é verificar se a entrega está pronta de ponta a ponta. Ver também: [coesao-acoplamento.md](coesao-acoplamento.md), [padroes-de-projeto.md](padroes-de-projeto.md).
