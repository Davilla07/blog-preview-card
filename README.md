# Frontend Mentor - Solução do cartão de pré-visualização de blog

Esta é uma solução para o [desafio Blog preview card do Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Os desafios do Frontend Mentor ajudam você a aprimorar suas habilidades de codificação construindo projetos realistas.

## Sumário

- [Visão geral](#visão-geral)
  - [O desafio](#o-desafio)
  - [Captura de tela](#captura-de-tela)
  - [Links](#links)
- [Meu processo](#meu-processo)
  - [Ferramentas utilizadas](#ferramentas-utilizadas)
  - [O que aprendi](#o-que-aprendi)
  - [Desenvolvimento futuro](#desenvolvimento-futuro)
  - [Recursos úteis](#recursos-úteis)
- [Autor](#autor)

## Visão geral

### O desafio

Os usuários devem conseguir:

- Ver estados de hover e focus para todos os elementos interativos da página
- Visualizar o layout ideal dependendo do tamanho da tela do dispositivo
- Ver o card estilizado de acordo com as especificações do design

### Captura de tela

![alt text](../screenshot.jpg)


### Links

- URL da solução: [https://github.com/Davilla07/blog-preview-card](https://github.com/Davilla07/blog-preview-card)
- URL do site ao vivo: [https://davilla07.github.io/blog-preview-card](https://davilla07.github.io/blog-preview-card)

## Meu processo

### Ferramentas utilizadas

- HTML5 semântico
- Variáveis CSS (Custom Properties)
- Flexbox
- Workflow mobile-first
- CSS Reset
- Google Fonts (Figtree)
- Estados de hover e focus

### O que aprendi

Neste projeto, aprimorei meus conhecimentos em CSS moderno e boas práticas de desenvolvimento web. Aqui estão alguns dos principais aprendizados:

**CSS Custom Properties (Variáveis)**
Aprendi a organizar e utilizar variáveis CSS no seletor `:root` para facilitar a manutenção do código. Isso permitiu centralizar cores, fontes e medidas em um único local.

```css
:root {
  --color-background: hsl(47, 88%, 63%);
  --color-card: hsl(0, 0%, 100%);
  --font-weight-thin: 500;
  --font-weight-thick: 800;
  --border-radius: 15px;
}