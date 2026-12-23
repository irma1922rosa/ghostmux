# GhostMux

Interface web estilo Termux para esconder e revelar áudios (Codec2) e arquivos compactados em texto invisível compatível com WhatsApp.

**Acesse online:** https://ghostmux.pages.dev/

## Recursos

- **Áudio com Codec2 (WebAssembly):** comprime áudios em 8 kHz (modos `3200` a `700C` bps) escolhendo automaticamente a melhor qualidade dentro do limite de caracteres do WhatsApp.
- **Arquivos compactados (gzip):** usa a API nativa `CompressionStream` para compactar textos, imagens, PDFs e outros arquivos pequenos.
- **Texto invisível Unicode:** embute os bytes em caracteres invisíveis (Variation Selectors) anexados a um poema ou mensagem visível.
- **100% local no navegador:** nenhum arquivo é enviado para servidores externos.
- **Abertura sem download:** arquivos revelados podem ser baixados ou abertos diretamente em nova aba.

## Como usar

1. Acesse [https://ghostmux.pages.dev/](https://ghostmux.pages.dev/).
2. Digite `.` e pressione **Enter** para abrir o menu.
3. Escolha `1` (**Esconder**), digite um poema/texto, pressione Enter e selecione o arquivo. O GhostMux gera e baixa `poema_arquivo.txt`.
4. Escolha `2` (**Revelar**), cole o texto recebido (ou digite `3` para colar da área de transferência) e escolha baixar (`1`) ou abrir em nova aba (`2`).

## Formatos compatíveis

- **Áudio:** `.mp3`, `.wav`, `.ogg`, `.m4a`, `.aac`, `.flac`, `.opus`, `.weba`
- **Texto e código:** `.txt`, `.md`, `.json`, `.csv`, `.html`, `.css`, `.js`, `.ts`, `.py`, `.xml`, `.yaml`, `.yml`, `.log`, `.ini`, `.sh`, `.sql`, `.svg`
- **Outros:** `.mp4`, `.webm`, `.zip`, `.png`, `.jpg`, `.pdf` (limitado ao tamanho máximo aceito pelo WhatsApp)

## Deploy

Basta publicar este repositório estático no Cloudflare Pages (sem build command, diretório de saída `/`). Os arquivos `robots.txt`, `sitemap.xml`, `_headers`, `site.webmanifest`, `favicon.svg`, `apple-touch-icon.png` e `og-image.png` já estão prontos para indexação e compartilhamento.
