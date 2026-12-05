# TelaClub - Resumidamente:
Sala de transmissão de tela + chat de voz e texto para jogar/assistir com amigos. Vídeo e voz ponto a ponto (WebRTC), funciona em LAN ou VPN (ZeroTier, Radmin VPN(Recomendado), OpenRad, NordVPN Meshnet). Node.js, sem banco de dados.

# 📺 TelaClub

Sala de transmissão de tela + voz + chat para você e seus amigos, tudo pelo navegador.
Um PC (o host) roda o servidor; cada amigo abre o link e entra na sala.
Sem conta, sem banco de dados e sem serviço de terceiros: tudo roda na sua máquina.

## Como funciona
- O host roda um servidor Node.js (Express + WebSocket) com HTTPS e certificado local autoassinado,
  gerado sozinho. O servidor só faz a "sinalização" (quem está na sala, quem transmite, troca de
  dados de conexão) e entrega a página.
- Vídeo e voz vão **direto de um aparelho para o outro** (WebRTC, ponto a ponto), sem passar
  pelo servidor. Por isso a latência é baixa e o servidor é leve.
- No terminal, o servidor mostra um link para cada rede detectada (LAN, ZeroTier, Radmin/OpenRad,
  NordVPN Meshnet). Cada amigo usa o link da rede em que está com você.

## Redes para jogar de longe
ZeroTier, Radmin VPN, OpenRad e NordVPN Meshnet (Rede Mesh), além da rede local (LAN).
O servidor identifica cada rede pelo adaptador/IP e rotula os links. Todos na sala devem usar
a mesma rede. No terminal, cada aparelho novo que chega aparece com o IP, para diagnosticar
quem não consegue conectar.

## Transmissão de tela
- Compartilha tela, janela ou aba, com ou sem áudio.
- Qualidades: Automático (padrão), 1080p30, 1080p60, 1440p60, 4K30 e Original 60 fps.
- **Qualidade automática:** a cada poucos segundos mede se o PC ou a rede estão no limite e
  baixa (ou sobe) resolução, fps e bitrate sozinha, avisando quando muda.
- Escolha de codec de vídeo (inclui H.264, que alivia o processador usando a placa de vídeo).
- Preferência entre manter a fluidez ou a nitidez da imagem.
- Opção de capturar o áudio só da janela escolhida (para o Discord não entrar na transmissão).
- Quem assiste pode ajustar latência × estabilidade (Baixa, Equilibrada ou Estável),
  ver estatísticas (ice, kbps, perda) e usar tela cheia.

## Voz
- Chamada de voz ponto a ponto, com microfone, fone, volume individual de cada pessoa
  e indicador visual de quem está falando.
- Perfis de áudio: **Isolamento de voz** (remove ruído com IA, usando RNNoise, mais porta de
  ruído e cancelamento de eco), **Estúdio** (som natural, 128 kbps) e **Personalizado**.
- Teste de microfone com "ouvir minha voz" e escolha de entrada e saída de áudio.
- O filtro roda no PC de quem fala.

## Chat de texto
- Canais configuráveis em `channels.json` (padrão: Bate-Papo, Jogos e Memes).
- Envio de fotos (até 4 por mensagem), GIFs, vídeos, áudios, mensagens de voz e arquivos,
  com prévia e barra de progresso, por botão "+", colar ou arrastar. Executáveis são bloqueados.
- Visualizador de imagens com setas e zoom.
- Prévia de links (título, descrição e miniatura), buscada pelo servidor
  só na internet pública, com bloqueio de endereços de rede local por segurança.
- Texto formatado estilo Discord (negrito, itálico, sublinhado, tachado, títulos, spoiler,
  código e blocos de código), com atalhos Ctrl+B/I/U.
- Menções com `@` e `@everyone`, com som próprio e contador de não lidas.
- Spoiler em fotos e vídeos, emojis por categorias, editar e apagar as próprias mensagens.
- O chat **não é gravado**: fica só na memória do servidor e some ao desligá-lo
  (limites de mensagens e de memória configuráveis).

## Estabilidade
- Reconexão automática à sala em até 30 s sem perder o lugar.
- O player reconecta sozinho se a imagem congelar ou a rota cair.
- Chamadas de voz que caem são refeitas automaticamente.
- Espectador que some deixa de consumir upload do host.
- Mantém a tela ligada enquanto você assiste ou transmite.

## Personalização
- Temas: Roxo, Escuro, Claro, Fire, Personalizado e packs Rockstar/GTA VI e Universo Universal.
- Perfil com cor e fonte do nome (inclui a Pricedown).
- Sons configuráveis para entrada na sala, mensagem e menção.

## No celular
Dá para assistir, conversar por voz e usar o chat. Transmitir a tela não funciona
em celular (limitação dos navegadores).

## Tecnologias
Node.js, Express, ws (WebSocket), WebRTC, certificado local (selfsigned), RNNoise (WebAssembly)
via AudioWorklet. Frontend em um único `index.html`, sem frameworks.

## Créditos
Redução de ruído por IA: RNNoise (Xiph.Org, BSD-3-Clause), empacotado por Jitsi / @timephy/rnnoise-wasm (Apache-2.0).

SE QUISER DOAR:
https://nubank.com.br/cobrar/1g66o1/6b138050-79a7-4181-bcb7-a14758daebac
