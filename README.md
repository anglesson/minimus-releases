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

## Formato do feed

```json
{
  "version": "1.1.0",
  "url": "https://github.com/anglesson/minimus-releases/releases/download/v1.1.0/minimus-1.1.0-arm64.dmg",
  "notes": "Novidades desta versão.",
  "publishedAt": "2026-12-30"
}
```

- `version`: versão semver mais recente (prefixo `v` opcional).
- `url`: link direto HTTPS para o instalador; deve apontar para um asset de Release público.
- `notes`: texto simples exibido no aplicativo (opcional, até 4000 caracteres).
- `publishedAt`: data de publicação em texto (opcional).

## Publicando uma nova versão

1. No repositório do app, atualize a versão em `package.json` e `apps/desktop/package.json`.
2. Gere os instaladores (`npm run dist:mac`, `npm run dist:win` ou `npm run dist:linux`).
3. Crie uma Release aqui com a tag correspondente (ex.: `v1.2.0`) e anexe os artefatos.
4. Copie o link direto do asset (ex.: `minimus-1.2.0-arm64.dmg`).
5. Atualize `docs/latest.json` com a nova `version`, `url`, `notes` e `publishedAt`.
6. Faça commit e push em `main`. O GitHub Pages publica o novo feed automaticamente.

> Importante: anexe os artefatos à Release **antes** de atualizar o `latest.json`, para evitar links quebrados.

## Limites e observações

- Não faça commit de DMGs/ZIPs neste repositório: o limite de arquivo do Git é 100 MB e o instalador atual tem ~149 MB. Use os assets das Releases (limite de 2 GB por arquivo).
- O GitHub Pages pode levar alguns minutos para atualizar o `latest.json` por causa de cache.
