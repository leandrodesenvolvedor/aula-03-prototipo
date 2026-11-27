# Padaria Pão Quente — o primeiro wireframe

## Estrutura de pastas

```
padaria/
├── index.html                    ← (já existia, da Aula 2)
└── docs/
    ├── wireframe-desktop.png     ← ENTREGA: o frame Desktop exportado
    ├── wireframe-desktop-figma.svg ← o mesmo frame, para arrastar para dentro do Figma
    ├── fluxo-navegacao.png       ← o caminho do visitante pela página
    └── README.md
```

Copie a pasta `docs/` para dentro da sua pasta `padaria`, ao lado do `index.html`.

## O wireframe

Frame **Desktop, 1440 px de largura**, baixa fidelidade: caixas cinza no lugar dos textos e retângulos com X
no lugar das imagens. Só usa cinza, preto e branco.

| Faixa (nome da camada) | O que tem | No `index.html` |
|---|---|---|
| `header` (+ `nav`) | marca à esquerda, 3 itens de menu à direita | `<header>` com `<h1>` e `<nav>` |
| `section-hero` | título, frase, botão "Ver produtos" e retângulo com X para a foto | **ainda não existe**: criar `<section id="hero">` antes de `#produtos` |
| `section-produtos` | título + **5 cartões** (foto, nome, descrição, preço) | `<section id="produtos">` |
| `section-encomendas` | título, texto, botão "Fazer encomenda" e foto | `<section id="encomendas">` |
| `section-contato` | título, telefone, WhatsApp, botão "Ligar agora" e mapa | `<section id="contato">` |
| `footer` | endereço, links e direitos | `<footer>` com `<address>` |

## Levando para o Figma

1. No Figma, crie um arquivo novo e renomeie para **Padaria — wireframe**.
2. Arraste o `wireframe-desktop-figma.svg` para dentro do arquivo. Ele entra com **1440 px** e com as camadas
   já nomeadas (`header`, `section-hero`, `section-produtos`...).
3. Selecione o grupo `Desktop` e aperte **Ctrl+Alt+G** (*Frame selection*) para transformar o grupo em frame.
   Renomeie o frame para **Desktop**.
4. Se quiser os nomes exatamente como no CSS, dê dois cliques em cada camada e troque o hífen por `#`
   (`section-hero` → `section#hero`). O Figma aceita `#` no nome da camada, mas o arquivo SVG não aceita.
5. **Auto layout dos cartões:** abra `section-produtos` › `cartoes`, selecione os 5 cartões (`cartao-1` a `cartao-5`)
   e aperte **Shift+A**. No painel da direita, deixe a direção **horizontal** e o espaçamento em **24**.
6. **Exportar:** selecione o frame `Desktop`. No painel da direita, em *Export*, clique em **+**, escolha **PNG**
   e clique em *Export Desktop*. Salve como `padaria/docs/wireframe-desktop.png`, no lugar do PNG desta pasta.

## O fluxo de navegação

O visitante entra pelo hero e segue por "Ver produtos" até as encomendas. Lá ele vê se o pedido tem 1 dia de
antecedência: se não tiver, escolhe outra data; se tiver, vai para o contato (ligar ou WhatsApp). Pelo menu,
ele também pode ir direto do hero ao contato. Do contato, o menu do rodapé leva de volta ao topo.

## Checklist do "Confira"

- [ ] **Mudar o espaçamento no auto layout move os 5 cartões juntos**: faça no Figma (passo 5). Troque 24 por 40
  e veja os 5 cartões se reposicionarem juntos, com o mesmo espaço entre eles.
- [x] **Nenhuma cor aparece no desenho**: o wireframe só usa preto, branco e tons de cinza.
- [x] **Cada faixa tem o nome de uma seção do `index.html`**: `header`, `section-hero`, `section-produtos`,
  `section-encomendas`, `section-contato` e `footer`. A seção `#hero` ainda precisa ser criada no `index.html`.
