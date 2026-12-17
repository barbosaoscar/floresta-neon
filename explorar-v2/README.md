# Lunar Explorer VR — v0.2

Protótipo WebXR para Meta Quest 3. Terreno procedural 3D, crateras, rochas instanciadas, textura de regolito, campo estelar, faixa galáctica e planeta Terra estilizado.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub.
2. Envie `index.html` e `README.md` para a raiz da branch `main`.
3. Abra Settings → Pages.
4. Em Build and deployment, selecione Deploy from a branch → `main` → `/(root)`.
5. Abra o endereço HTTPS publicado no navegador do Meta Quest 3.
6. Clique em **Enter VR**.

## Controles
- Quest 3: analógico esquerdo para caminhar; movimento da cabeça para olhar.
- Desktop: WASD/setas para caminhar; arrastar mouse para olhar.

## Limitações conhecidas
- Este é um protótipo visual procedural, não um cenário científico ou uma reprodução fotogramétrica da Lua.
- A Terra e a Via Láctea são aproximações estilizadas criadas proceduralmente; não são mapas astronômicos de precisão.
- Three.js é carregado por CDN, portanto o navegador precisa de internet.
- O modo VR exige navegador compatível com WebXR e HTTPS.
- A leitura do analógico pode variar entre navegadores/firmwares; deve ser validada no headset.
- A movimentação não está conectada à esteira física.
- A geometria e os efeitos precisam de testes de desempenho no Quest 3. Se houver quedas de quadros, reduza resolução, quantidade de partículas e segmentos do terreno.
- Para uso em esteira, valide conforto e segurança em baixa velocidade e com supervisão. Movimento virtual pode causar enjoo.
