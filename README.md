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
    "linux-x64": "https://github.com/anglesson/minimus-releases/releases/download/v1.1.0/minimus-1.1.0-x86_64.AppImage"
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
| `linux-x64` | Linux x64 | `minimus-<versão>-x86_64.AppImage` (`.deb`: `minimus-<versão>-amd64.deb`) |
| `linux-arm64` | Linux ARM64 | AppImage ARM64 (opcional) |

- `version`: versão semver mais recente (prefixo `v` opcional).
- `downloads`: URLs HTTPS diretas para os assets de Release públicos. O app escolhe a chave conforme `process.platform-process.arch`.
- Se a plataforma do usuário não estiver em `downloads`, o app avisa que há atualização, mas não há instalador para aquela plataforma.
- `notes`: texto simples exibido no aplicativo (opcional, até 4000 caracteres).
- `publishedAt`: data de publicação em texto (opcional).

### Compatibilidade com o formato antigo

O app ainda aceita feeds no formato legado `{ "version", "url", "notes", "publishedAt" }`, usado quando só existe uma plataforma. Prefira `downloads` para novas versões.

## Publicando uma nova versão (automático)

O fluxo normal é:

1. No repositório do app, atualize a versão em `package.json` **e** `apps/desktop/package.json` (elas precisam ser iguais).
2. Faça merge/push na `main` do repositório do app.
3. Crie e envie a tag `v<versão>` (ou rode manualmente **Actions → Release Desktop → Run workflow**).
4. O workflow **Release Desktop** compila macOS (arm64), Windows (x64) e Linux (x64), cria e empurra a tag (se ainda não existir), publica os instaladores na Release deste repositório e atualiza `docs/latest.json`.
5. O GitHub Pages publica o novo feed automaticamente.

Para o passo 4 publicar a Release e atualizar o feed, é necessário configurar no repositório do app o secret `MINIMUS_RELEASES_TOKEN` (fine-grained PAT restrito a `anglesson/minimus-releases` com `Contents: Read and write`). Sem o secret, o workflow ainda gera a tag e os artefatos do build, mas não publica a Release nem altera o feed.

Também é possível rodar manualmente em **Actions → Release Desktop → Run workflow**, informando a tag (ou deixando em branco para usar a versão do `package.json`) e notas opcionais.

## Workflow de build

O repositório principal do app contém `.github/workflows/release-desktop.yml`:

- Dispara em tags `v*` e manualmente (`workflow_dispatch`).
- Compila macOS arm64, Windows x64 e Linux x64 em runners separados.
- Cria a tag (quando disparado manualmente) após o build dos três sistemas passar.
- Publica os instaladores na Release de `minimus-releases` e atualiza `docs/latest.json` quando o secret `MINIMUS_RELEASES_TOKEN` está configurado.

## Proteção do repositório

- A branch `main` possui ruleset que bloqueia force-push, deleção e pushes diretos de terceiros (exigindo PR), com bypass para o publicador (`anglesson`) — necessário para o workflow atualizar `docs/latest.json`.
- Tags `v*` possuem ruleset que bloqueia deleção e atualização.

## Limites e observações

- Não faça commit de DMGs/ZIPs neste repositório: o limite de arquivo do Git é 100 MB e o instalador tem ~149 MB. Use os assets das Releases (limite de 2 GB por arquivo).
- O GitHub Pages pode levar alguns minutos para atualizar o `latest.json` por causa de cache.
- Builds sem certificado de assinatura geram avisos do Gatekeeper (macOS) e do SmartScreen (Windows).
