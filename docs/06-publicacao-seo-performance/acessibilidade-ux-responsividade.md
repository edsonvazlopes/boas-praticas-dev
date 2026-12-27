# UX, Acessibilidade e Responsividade

## Por que isso importa

Um visitante que abre seu site no celular e encontra texto pequeno demais para ler, um botão que não cabe na tela, ou um menu que não funciona com o polegar, não vai ficar tentando entender o que aconteceu — ele simplesmente sai. Em um site ou sistema público, isso acontece em segundos: a pessoa decide ficar ou ir embora antes mesmo de ler o conteúdo. E não é só sobre celular: alguém que navega por teclado (porque não consegue usar mouse, ou simplesmente prefere) também desiste rápido de um site onde o teclado "trava" num campo e não sai dali.

UX, acessibilidade e responsividade não são polimento final — são parte do produto, tão importantes quanto o backend funcionar.

---

## O que é, na prática

Esse pilar responde a um conjunto de perguntas bem concretas:

```txt
A pessoa consegue usar?
No celular funciona?
O texto é legível?
O contraste é bom?
Dá para navegar pelo teclado?
Os botões são claros?
```

Três ideias separadas, que costumam ser tratadas junto:

- **UX** (experiência do usuário) — o site é fácil de entender e usar, sem confundir quem está navegando?
- **Acessibilidade** — pessoas com alguma limitação (visual, motora, cognitiva) conseguem usar o site também? Isso inclui quem usa leitor de tela, quem não usa mouse, quem tem dificuldade para ler texto com baixo contraste.
- **Responsividade** — o site se adapta a telas de tamanhos diferentes (celular, tablet, desktop) sem quebrar o layout ou esconder conteúdo importante.

---

## Exemplo

Ruim — um botão que parece clicável, mas não é navegável por teclado e não tem texto que um leitor de tela consiga anunciar:

```html
<div class="botao-comprar" onclick="comprar()">
  <img src="icone-carrinho.png" />
</div>
```

Quem navega só com mouse talvez nem note o problema. Mas quem usa teclado não consegue chegar até esse "botão" (uma `div` não recebe foco de teclado por padrão), e quem usa leitor de tela só ouve "imagem", sem saber que aquilo compra algo.

Melhor — um elemento semântico, navegável por teclado e com texto acessível:

```html
<button class="botao-comprar" onclick="comprar()" aria-label="Comprar produto">
  <img src="icone-carrinho.png" alt="" />
</button>
```

O `<button>` já vem com navegação por teclado e foco visível de fábrica. O `aria-label` garante que um leitor de tela anuncie "Comprar produto", não apenas "botão" ou "imagem".

---

## O que entra

```txt
layout mobile
hierarquia visual
contraste
semântica HTML
alt em imagens
formulários claros
feedback de erro
estados de loading
navegação simples e por teclado
```

O checklist detalhado de verificação fica na [seção 16 e 17 do checklist de publicação](../06-publicacao-seo-performance/checklist-seo-performance-publicacao.md#16-responsividade-e-mobile-first) (responsividade e acessibilidade). Use este documento como referência conceitual e aquele como lista de verificação antes de publicar.

---

## Erros comuns de quem está aprendendo

```txt
usar <div> com onclick em vez de <button> ou <a> — perde navegação
  por teclado, foco visível e leitura por leitor de tela de graça;
testar responsividade só redimensionando a janela do navegador no
  desktop, sem nunca abrir o site num celular real;
confiar só na cor para comunicar erro ou sucesso (texto vermelho
  sem nenhum ícone ou palavra "erro") — quem não distingue bem
  aquela cor não percebe a mensagem;
esquecer o atributo alt nas imagens, ou preencher com texto inútil
  como "imagem1.jpg" em vez de descrever o que a imagem mostra.
```

---

## Checklist rápido

- [ ] O site/sistema funciona bem no celular.
- [ ] A navegação é clara e utilizável por teclado.
- [ ] O contraste é adequado.
- [ ] Imagens relevantes têm texto alternativo.
- [ ] O HTML usa semântica adequada.
- [ ] Formulários têm mensagens de erro claras.
- [ ] Estados de carregamento e erro foram considerados.

---

## Para praticar

Abra uma página do seu projeto e tente navegar só com a tecla Tab do teclado, sem tocar no mouse.

1. Consegue chegar a todos os botões e links importantes?
2. O elemento com foco fica visualmente destacado (contorno, sombra, mudança de cor)?
3. Redimensione a janela até a largura de um celular (ou abra em um celular real) e veja se algum texto fica ilegível ou algum botão fica cortado.

---

## Ver também / próxima aula

[checklist-seo-performance-publicacao.md](checklist-seo-performance-publicacao.md) (próxima aula) — checklist completo de publicação, que inclui as seções de responsividade e acessibilidade detalhadas neste documento.
