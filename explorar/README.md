# Lunar Explorer VR

Protótipo de exploração lunar em WebXR para Meta Quest 3, usando Three.js.

## Como testar
1. Publique o conteúdo deste repositório no GitHub.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, branch `main` e pasta `/ (root)`.
4. Aguarde o endereço `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.
5. Abra esse endereço no navegador do Meta Quest 3.
6. Permita o modo VR e toque em **Enter VR**.

O WebXR exige HTTPS; GitHub Pages fornece HTTPS.

## Controles
- Meta Quest: analógico esquerdo para caminhar; cabeça para olhar ao redor.
- Desktop: WASD ou setas para caminhar; arraste o mouse para olhar.

## Observações
- Este é um protótipo inicial, não um produto comercial final.
- O cenário é gerado em tempo real. O terreno é 3D; estrelas e Via Láctea são partículas; a Terra usa uma textura procedural estilizada.
- O navegador do Quest precisa de conexão à internet para carregar Three.js pelo CDN.
- A entrada em VR depende do suporte WebXR do navegador e das permissões do headset.
- A movimentação virtual pode causar enjoo. Comece devagar, em sessões curtas e sem correr em uma esteira até validar conforto e segurança.
- A movimentação ainda não está conectada a uma esteira física. Essa integração será uma etapa posterior, por exemplo via Bluetooth LE, se a esteira disponibilizar velocidade/cadência.
- Para uso comercial, será necessário testar desempenho, conforto, acessibilidade, segurança e licenças dos recursos utilizados.
