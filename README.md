# Atualizações do Nexion Launcher

Repositório público usado pelo botão **ATUALIZAR APP** para consultar a versão mais recente e baixar o APK completo. Este repositório contém somente o manifesto e os artefatos de distribuição; a source do cliente não está incluída.

## Como publicar uma nova versão

1. Aumente `versionCode` e `versionName` no app (por exemplo, `109` e `build_1.0.4`).
2. Compile e assine o APK com a mesma chave usada nas instalações existentes.
3. Crie uma GitHub Release com tag igual ao `versionName`, por exemplo `build_1.0.4`, e anexe o arquivo com o nome `nexion-launcher.apk`.
4. Atualize `launcher_update.json` na branch `main`, preenchendo `version` e `update_url` com a URL direta do arquivo da Release.

O formato do manifesto é:

```json
{
  "update": true,
  "version": "build_1.0.4",
  "update_url": "https://github.com/GuilhermeNv/nexion-launcher-updates/releases/download/build_1.0.4/nexion-launcher.apk"
}
```

O launcher compara `version` com a versão instalada. A instalação continua sujeita à autorização da origem e à confirmação do instalador Android. APKs anteriores que apontavam para o domínio antigo precisam receber esta versão atualizada manualmente uma vez; as versões seguintes podem consultar este manifesto.
