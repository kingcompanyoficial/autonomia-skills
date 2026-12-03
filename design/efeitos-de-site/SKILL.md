---
name: efeitos-de-site
description: "Dez efeitos de site que fogem da cara de IA, pedidos pelo nome: revelação líquida pelo cursor, voo 3D pela página, objetos com física, partículas que se desfazem, cartões elásticos no scroll, produto que gira, túnel de velocidade, abertura por máscara, carrossel em cilindro e cursores montando a página. Use quando o usuário quiser animação, efeito, hero diferente, site com impacto ou citar um desses efeitos."
---

# Efeitos de site com nome

Pedir "um site bonito" devolve sempre o mesmo site. Pedir um efeito pelo nome e descrever o comportamento diz ao agente o que construir.

## Antes de codar

1. Descubra a stack do projeto e onde o efeito entra (hero, seção, cartões).
2. Escolha **um** efeito por vez.
3. Se houver site de referência, peça um print ou uma gravação de tela.
4. Confirme que o efeito ajuda o objetivo da página. Se atrapalhar a leitura ou o botão principal, diga.

## Os dez efeitos

| Efeito | Comportamento | Com o que fazer | Peso |
|---|---|---|---|
| Revelação líquida (liquid cursor reveal) | Duas imagens empilhadas; o cursor abre uma máscara de borda orgânica, com rastro que some, mostrando a de baixo | Three.js e shader | Alto |
| Voo pela página (3D page flythrough) | No scroll, a página inclina para trás e a câmera avança sobre ela | CSS `perspective`, GSAP ScrollTrigger | Médio |
| Objetos com física (click momentum) | Peças caem, colidem e empilham; o cursor empurra; o clique troca a paleta | Matter.js | Médio |
| Desintegração em partículas | Uma forma feita de pontos se espalha perto do cursor e volta | Three.js com shaders ou GPGPU | Alto |
| Genie no scroll | Cartões afinam numa ponta conforme a velocidade e voltam com elasticidade | Shader WebGL ou filtro SVG | Médio |
| Giro de produto | Modelo 3D fixo gira 360° no scroll; o rótulo troca enquanto está de costas | Three.js, arquivo `.glb`, ScrollTrigger | Alto |
| Túnel de velocidade (hyperspace) | O scroll leva a câmera por um túnel de imagens; mais rápido, mais esticado | Three.js, variando o campo de visão | Alto |
| Abertura por máscara (clip-path reveal) | A tela começa numa linha fina e abre até ficar cheia | CSS `clip-path: inset()` | Leve |
| Carrossel em cilindro | Cartões em volta de um cilindro inclinado; o da frente fica maior e nítido | CSS 3D ou Three.js | Médio |
| Construção por cursores | Cursores com nome desenham caixas, digitam e posicionam cada seção | GSAP com ScrollTrigger | Médio |

Iniciante: comece pela **abertura por máscara**.

## Regras para qualquer efeito

- Conteúdo continua legível e clicável.
- Respeite `prefers-reduced-motion`: quem pede menos movimento vê a versão parada.
- Faça versão leve para celular nos efeitos de peso alto.
- Pause a animação quando a seção sair da tela.
- Confira a licença de bibliotecas, modelos 3D, imagens e vídeos antes de usar. Não copie marca ou arte de outro site.

## Antes de entregar

Abra a página, veja em tela larga e no celular, role devagar e rápido, e diga o que testou.
