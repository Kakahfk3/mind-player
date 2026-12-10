# MIND Player

Player web para incorporar à página META no Notion.

## Uso
1. Abra o site publicado.
2. Cole um link de vídeo do YouTube ou YouTube Music (vídeo individual ou playlist).
3. Use play/pause, anterior/próxima, repetição da faixa e barra de progresso.

## Limitações
- Usa a YouTube IFrame Player API; não acessa sua conta pessoal, biblioteca ou playlists privadas.
- O YouTube precisa permitir a incorporação do vídeo. Alguns vídeos podem apresentar erro.
- O vídeo incorporado permanece visível; os controles nativos são ocultados.
- Anterior/próxima funcionam com playlists. Em vídeo individual não existe fila.
- A repetição implementada repete a faixa atual.
- Título e canal vêm dos dados fornecidos pelo YouTube.

## GitHub Pages
Em Settings → Pages, selecione **GitHub Actions** como Build and deployment. O workflow publica automaticamente a branch main.

Endereço esperado: https://kakahfk3.github.io/mind-player/

## Notion
Na página META, adicione um bloco **Embed** e cole o endereço publicado.
