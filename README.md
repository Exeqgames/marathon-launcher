# Marathon Launcher

Минималистичный Android-лаунчер в стиле Marathon (чёрный текстовый интерфейс, список приложений, поиск).

## Сборка в GitHub Actions

Workflow: `.github/workflows/build.yml`

Сборка запускается автоматически при:
- push в `main`/`master`
- создании тега `v*` (APK также прикрепляется к GitHub Release)
- Pull Request
- ручном запуске (`workflow_dispatch`)
- API-событии `repository_dispatch` (тип `build-apk`)

### Ручной запуск
GitHub → **Actions** → **Build Android APK** → **Run workflow**.

### Запуск через API (workflow_dispatch)

```bash
curl -X POST \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer <GITHUB_TOKEN>" \
  https://api.github.com/repos/<OWNER>/<REPO>/actions/workflows/build.yml/dispatches \
  -d '{"ref":"main"}'
```

### Запуск через API (repository_dispatch)

```bash
curl -X POST \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer <GITHUB_TOKEN>" \
  https://api.github.com/repos/<OWNER>/<REPO>/dispatches \
  -d '{"event_type":"build-apk"}'
```

> Нужен токен GitHub с правом `actions:write` (или `repo` для приватного репозитория).

## Результат
- APK в **Artifacts** запуска workflow (`marathon-launcher-debug`)
- При пуше тега `v*` APK прикрепляется к **Releases**

## Локальная сборка (на машине с Android SDK)

```bash
gradle assembleDebug
```

APK: `app/build/outputs/apk/debug/`
