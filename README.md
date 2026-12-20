# DDHC Studio · fontes e HTML portátil

Este repositório contém o pacote do aplicativo em `aplicativo/`. Para abrir localmente, use `aplicativo/DDHC_Studio_0.10.html`. Para regenerar o arquivo portátil a partir dos módulos, no diretório `aplicativo/`, execute `node gerar.mjs`.

## Mídias compartilhadas

Com **Compartilhar história** ativo, o DDHC transmite metadados no canal CRDT e tenta transferir originais de mídia até 16 MiB por arquivo em fragmentos cifrados com AES-GCM. Os bytes são cifrados antes do MQTT público; ainda assim, o broker pode observar metadados e bloquear mensagens. Mantenha os dois aparelhos conectados. O código da história é um segredo portador, sem identidade individual ou revogação automática.

O compartilhamento de mídia foi implementado no transporte, mas a suíte automatizada não substitui um teste entre dois aparelhos. Arquivos maiores que 16 MiB, ausentes no IndexedDB de origem ou recusados por quota não chegam ao outro dispositivo.

Não inclua chaves API ou dados privados neste repositório. Configure segredos somente no processo local do servidor, fora do HTML público.
