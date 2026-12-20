# DDHC Studio · publicação

Aplicativo portátil DDHC Studio 0.10. A raiz serve `index.html` como entrada; o HTML do aplicativo e guias de usuário ficam em `aplicativo/`.

## GitHub Pages

Configure Pages para publicar a branch `main` a partir da raiz do repositório. O site é estático; integrações que precisem de segredos permanecem locais e não estão expostas publicamente.

A cópia publicada nesta branch corresponde ao HTML local gerado em 20/12/2026. As mídias ficam no navegador e o compartilhamento entre dispositivos usa o canal MQTT público cifrado; arquivos >16 MiB não sincronizam automaticamente. Ainda é necessário validar transferência real entre dois aparelhos antes de declarar sincronização de mídia verificada.
