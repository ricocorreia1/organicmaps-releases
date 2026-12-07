# organicmaps-releases

Manifest e APKs do meu fork do **Organic Maps** (código-fonte em [ricocorreia1/organicmaps](https://github.com/ricocorreia1/organicmaps), branch `aircraft-route-mode`).

O app consulta `manifest.json` na branch `main` ao abrir o mapa (no máximo uma vez a cada 15 minutos). Quando o `versionCode` publicado aqui é maior que o instalado, aparece o aviso **"Atualização disponível"**. Aceito → baixa o APK da release → confere o SHA-256 → instala via `PackageInstaller.Session`, depois de verificar que o APK tem o mesmo pacote e a mesma chave de assinatura do app instalado.

## Estrutura

- `manifest.json` — apontador da última versão:
  ```json
  {
    "applicationId": "app.organicmaps.profileable",
    "versionCode": 26120704,
    "versionName": "2026.12.07-4",
    "notes": "Uma linha resumindo a mudança.",
    "apks": {
      "arm64-v8a": { "url": "https://github.com/ricocorreia1/organicmaps-releases/releases/download/v26120704/OrganicMaps-26120704-arm64-v8a.apk", "sha256": "<hex>" },
      "x86_64": { "url": "...", "sha256": "<hex>" }
    }
  }
  ```
- Cada versão é uma GitHub Release com tag `v<versionCode>` e um APK por arquitetura.

## Publicar uma nova versão

No repositório do código, com tudo commitado:

```bash
tools/unix/publish_ota.sh "Resumo da mudança"
```

O script compila os APKs, cria a release e atualiza o `manifest.json`. O `versionCode` vem da data e do número de commits do dia, então cada commit novo gera uma versão maior.

Os APKs são assinados com a chave de debug da máquina que compila; uma atualização só instala por cima de um app assinado com essa mesma chave.
