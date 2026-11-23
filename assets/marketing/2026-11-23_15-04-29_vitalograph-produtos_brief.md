# Brief — 23/11/2026 — Vitalograph

- Pedido: duas imagens de produtos a partir das indicações enviadas por Jefferson Almeida.
- Formatos: Story vertical 9:16 (Alpha) e Feed quadrado 1:1 (Pneumotrac com RMS).
- Referência editorial: `assets/referencias/image.png`, papel `education` e `product`; base de linguagem azul/ciano, hierarquia tipográfica, fotografia profissional e rodapé branco.
- Logo oficial fornecida ao ImageGen: `assets/logo/logo.png`, indicada em `config/identidade-visual.json`.
- Story: `2026-11-23_15-04-29_alpha-vitalograph-story_v01.png`. Texto: “Alpha Vitalograph”; “Espirometria na rotina profissional”; “Conheça no AquiNoSite”. Página do cliente: https://www.aquinosite.com.br/espirometro-alpha-device-studio-tecnologia-em-touch-screen-vitalograph . Página do fabricante: https://vitalograph.com/products/alpha-spirometer . Foto de produto: `assets/referencias/produtos/espirometro-alpha-device-studio-vitalograph-oficial.jpg`.
- Feed: `2026-11-23_15-04-29_pneumotrac-rms-feed_v01.png`. Texto: “Pneumotrac com RMS”; “Conheça a solução Vitalograph”; “Saiba mais no AquiNoSite”. Página do cliente: https://www.aquinosite.com.br/espirometro-vitalograph-pneumotrac-com-rms-parte-nro-77700 . Página do fabricante: https://vitalograph.com/products/pneumotrac-with-rms . Foto de produto: `assets/referencias/produtos/espirometro-pneumotrac-rms-vitalograph-oficial.jpg`.
- Decisão editorial: dois itens distintos confirmados em páginas ativas do catálogo do cliente. O In2itive não foi escolhido porque a URL no catálogo local retornou 404 na verificação de hoje; o Lung Monitor BT Smart não consta do catálogo local consultado.
- Pipeline: artes finais produzidas integralmente pelo ImageGen; nenhuma edição, redimensionamento ou sobreposição posterior.

## Validação

- Inspeção visual: texto principal e modelos legíveis; proporções Story 9:16 e Feed 1:1. A logo foi gerada a partir da referência oficial, mas a identidade pixel a pixel não pôde ser comprovada.
- `npm run marketing:validate`: reprovado nos dois arquivos. O ImageGen entregou 941×1672 e 1254×1254, enquanto o validador exige 1080×1920 e 1080×1080. O OCR também não reconheceu integralmente os textos e a marca, apesar da leitura visual. Como a regra proíbe redimensionamento e edição posterior, estas artes permanecem como rascunhos não aprovados para publicação.
