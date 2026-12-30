# minimus-releases

Repositório público de distribuição do aplicativo **minimus**.

- **Feed de atualizações (GitHub Pages):** `https://anglesson.github.io/minimus-releases/latest.json`
- **Downloads:** assets anexados às Releases deste repositório.

## Estrutura

```text
docs/
├── .nojekyll
└── latest.json
```

## GitHub Pages

Em **Settings → Pages**:

- Source: **Deploy from a branch**
- Branch: `main`
- Folder: `/docs`

O arquivo `docs/latest.json` é servido publicamente após o deploy.

## Formato do feed (multi-plataforma)

```json
{
  "version": "1.1.0",
  "notes": "Novidades desta versão.",
  "publishedAt": "2026-12-30",
  "downloads": {
    "darwin-arm64": "https://github.com/anglesson/minimus-releases/releases/download/v1.1.0/minimus-1.1.0-arm64.dmg",
    "win32-x64": "https://github.com/anglesson/minimus-releases/releases/download/v1.1.0/minimus-1.1.0-setup.exe",
    "linux-x64": "https://github.com/anglesson/minimus-releases/releases/download/v1.1.0/minimus-1.1.0-x64.AppImage"
  }
}
```

### Chaves de `downloads`

| Chave | Sistema | Instalador esperado |
| --- | --- | --- |
| `darwin-arm64` | macOS Apple Silicon | `minimus-<versão>-arm64.dmg` |
| `darwin-x64` | macOS Intel | `minimus-<versão>-x64.dmg` |
| `win32-x64` | Windows x64 | `minimus-<versão>-setup.exe` |
| `win32-arm64` | Windows ARM64 | instalador ARM64 (opcional) |
| `linux-x64` | Linux x64 | `minimus-<versão>-x64.AppImage` |
| `linux-arm64` | Linux ARM64 | AppImage ARM64 (opcional) |

- `version`: versão semver mais recente (prefixo `v` opcional).
- `downloads`: URLs HTTPS diretas para os assets de Release públicos. O app escolhe a chave conforme `process.platform-process.arch`.
- Se a plataforma do usuário não estiver em `downloads`, o app avisa que há atualização, mas não há instalador para aquela plataforma.
- `notes`: texto simples exibido no aplicativo (opcional, até 4000 caracteres).
- `publishedAt`: data de publicação em texto (opcional).

### Compatibilidade com o formato antigo

O app ainda aceita feeds no formato legado `{ "version", "url", "notes", "publishedAt" }`, usado quando só existe uma plataforma. Prefira `downloads` para novas versões.

## Publicando uma nova versão

1. No repositório do app, atualize a versão em `package.json` e `apps/desktop/package.json`.
2. Gere os instaladores (`npm run dist:mac`, `npm run dist:win`, `npm run dist:linux`) ou use o workflow **Release Desktop** no GitHub Actions.
3. Crie uma Release aqui com a tag correspondente (ex.: `v1.2.0`) e anexe todos os artefatos.
4. Atualize `docs/latest.json` com a nova `version`, `downloads`, `notes` e `publishedAt`.
5. Faça commit e push em `main`. O GitHub Pages publica o novo feed automaticamente.

> Importante: anexe os artefatos à Release **antes** de atualizar o `latest.json`, para evitar links quebrados.

## Workflow de build

O repositório principal do app contém `.github/workflows/release-desktop.yml`, que compila macOS (arm64), Windows (x64) e Linux (x64) em runners separados e envia os instaladores como artefatos do workflow. Opcionalmente, com o secret `MINIMUS_RELEASES_TOKEN` configurado, o workflow publica os arquivos diretamente em uma Release deste repositório.

## Limites e observações

- Não faça commit de DMGs/ZIPs neste repositório: o limite de arquivo do Git é 100 MB e o instalador tem ~149 MB. Use os assets das Releases (limite de 2 GB por arquivo).
- O GitHub Pages pode levar alguns minutos para atualizar o `latest.json` por causa de cache.
- Builds sem certificado de assinatura geram avisos do Gatekeeper (macOS) e do SmartScreen (Windows).
