# Canais IPTV Brasil — streams testados

Playlist M3U: [`canais-brasil.m3u`](./canais-brasil.m3u)

Lista dos canais: [`canais-funcionando.txt`](./canais-funcionando.txt) · [`canais-funcionando.csv`](./canais-funcionando.csv)

## Uso no VLC

1. Copie o link **Raw** do arquivo `canais-brasil.m3u` no GitHub.
2. No VLC, escolha **Mídia → Abrir fluxo de rede** (ou **Rede → Abrir fluxo de rede** no celular) e cole o link.

## Como foi montada

- Contém apenas URLs únicas que passaram por uma leitura/decodificação de aproximadamente 2 segundos com FFmpeg no servidor em 28/12/2026.
- Resultado do lote: 135 URLs reproduziram, de 365 URLs únicas verificadas nas playlists de origem.
- A verificação não garante disponibilidade contínua; os servidores podem bloquear regiões, alterar URLs ou cair depois do teste.
- As URLs foram obtidas de listas comunitárias públicas (iptv-org e Free-TV/IPTV). Este repositório contém links, não hospeda vídeo, e a autorização de retransmissão/licenciamento de cada stream não foi verificada.

Fontes: [iptv-org Brasil](https://iptv-org.github.io/iptv/countries/br.m3u) · [Free-TV/IPTV Brasil](https://github.com/Free-TV/IPTV/blob/master/playlists/playlist_brazil.m3u8).
