<!-- Parte técnica (antigo README). O README.md da raiz é a vitrine para clientes. -->

# Pequenos Protetores · prévia interativa

Página de demonstração feita para a proposta da plataforma educativa **Pequenos Protetores** (crianças aprendendo a cuidar dos animais e da natureza). Personagens e textos são de exemplo.

## O que tem
- **Topo animado**: a cachorrinha Pipoca anda, pula e abana o rabo; sol girando, nuvens e passarinho voando.
- **História animada** ("Pipoca e o rio do parque"): 6 cenas, o cenário muda com a leitura (rio sujo → limpo, flores nascem), balão de fala e botão 🔊 que narra em português (Web Speech API do navegador).
- **Missão interativa**: recolher 5 lixos, dar água para a Pipoca e plantar 3 árvores; estrelas, barra de progresso, confete e medalha no fim. Funciona com toque, mouse e teclado (Tab + Enter).
- **Cards** com o que a plataforma completa teria (biblioteca, missões, área da família/escola, segurança).

## Como foi feito
Um único `index.html` com HTML, CSS e SVG animado por CSS, sem dependências nem build. Respeita `prefers-reduced-motion`. Fontes Baloo 2 e Nunito (Google Fonts).

## Rodar e publicar
- Local: abrir `index.html` no navegador.
- Vercel: importar o repositório (Framework Preset "Other", sem build, raiz do repo).

## Histórico
- 11/12/2026: primeira versão (topo, história, missão, cards).
