# GamingBude 2.0 – Launcher

Vollständiger Neuanfang. Keine Inhalte aus `ScumGamingBudeLauncher` oder dem alten 1.x-Produkt.

## Zweck

GitHub-Quelle für Launcher-Updates der GamingBude 2.0 Desktop-App.

Produktions-API (geplant im Launcher-Code):
`https://api.github.com/repos/ErnstSchubert/GamingBude2.0-Launcher/releases/latest`

## Geplante Release-Struktur (pro Tag `vX.Y.Z`)

Pflicht-Assets:

| Asset | Zweck |
|-------|--------|
| `version.json` | Version, `updateUrl`, **`sha256` (Pflicht)**, Release-Notes |
| `ScumGamingBudeLauncher_Update.zip` | Updater-Payload (EXE innerhalb der ZIP) |
| `ScumGamingBudeLauncher_Setup.exe` | Neuinstallation / Setup |

Optional:

| Asset | Zweck |
|-------|--------|
| `ScumGamingBudeLauncher.exe` | Einzel-EXE-Fallback |

### Beispiel `version.json`

```json
{
  "version": "2.0.0",
  "product": "Gaming Bude SCUM Launcher",
  "owner": "Ernst Schubert / Gaming Bude",
  "repository": "https://github.com/ErnstSchubert/GamingBude2.0-Launcher",
  "updateUrl": "https://github.com/ErnstSchubert/GamingBude2.0-Launcher/releases/download/v2.0.0/ScumGamingBudeLauncher_Update.zip",
  "setupUrl": "https://github.com/ErnstSchubert/GamingBude2.0-Launcher/releases/download/v2.0.0/ScumGamingBudeLauncher_Setup.exe",
  "sha256": "<SHA-256 der Update.zip in Kleinbuchstaben, 64 Hex>",
  "releaseNotes": "GamingBude 2.0.0"
}
```

**Regel:** Ohne gültige SHA-256 wird der Launcher das Update ablehnen.

## Was hier nicht hingehört

- Alter 1.x-Code oder 1.x-Releases
- Mod-PAKs (dafür ist `GamingBude2.0-Mods`)
- Tokens, Secrets, private Schlüssel

## Status

Repository angelegt. Noch kein Release hochgeladen.