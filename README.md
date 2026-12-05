# Parafusos em Tamanho Real

Página que ajuda a descobrir a medida de um parafuso usando a própria tela, para pedir o certo na loja ou buscar na internet.

**Use agora:** https://alanpdutra.github.io/parafusos-tamanho-real/

![Tela inicial](docs/screenshots/inicio.png)

## Como funciona

São quatro passos curtos:

1. **Tela:** você encosta um cartão bancário na tela e ajusta o desenho até ele ter o mesmo tamanho. O cartão tem medida padrão (85,6 × 53,98 mm), então a página descobre a escala real do seu monitor. Sem cartão, dá para usar uma régua.
2. **Comprimento:** você deita o parafuso sobre a régua desenhada, com a cabeça encostada na barra, e leva o marcador até a ponta. As setas pulam entre os tamanhos que existem para compra.
3. **Grossura:** você apoia o parafuso em pé, pela cabeça, e ajusta o círculo até ele ficar do tamanho da cabeça. A página converte isso na grossura do parafuso.
4. **Seu parafuso:** a página mostra a medida no formato que as lojas usam, como 6,0 × 90 mm.

O **modo técnico** mostra o parafuso desenhado em escala 1:1, com régua, vista de cima da cabeça e as cotas de comprimento e diâmetro.

| Calibração com cartão | Modo técnico |
|---|---|
| ![Calibração](docs/screenshots/calibracao.png) | ![Modo técnico](docs/screenshots/modo-tecnico.png) |

A página também avisa quando uma medida não faz sentido, como um diâmetro digitado sem a vírgula ou um comprimento que foi parar na coluna errada. A calibração fica salva no navegador.

## Rodar localmente

É um único `index.html`, sem build e sem dependências. Basta abrir no navegador.

## Licença

MIT
