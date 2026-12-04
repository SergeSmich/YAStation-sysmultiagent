# AGENTS.md — Quasar Bridge (YAStation-sysmultiagent)

Репозиторий: <https://github.com/SergeSmich/YAStation-sysmultiagent> — форк `skrashevich/quasar-bridge`.
Проект учит Яндекс Станцию отвечать своей нейросетью и управлять умным домом через Home Assistant.

## Что здесь есть

- `cmd/quasar-bridge/` — точка входа, HTTP-панель, маршруты, встроенные ассеты (`panel.js`, `panel.css` через `go:embed`).
- `internal/` — мост: маршрутизация, LLM-клиенты (`internal/llm`), роли/агенты, сисадмин, голос.
- `packaging/`, `install.sh`, `scripts/` — установка, пакеты и сопровождение станции.
- `docs/` — `design.md`, `guide.md`, `validation.md`.

## Проверки перед коммитом

```sh
go build ./...
go vet ./...
go test ./cmd/quasar-bridge ./internal/bridge -count=1
node --check cmd/quasar-bridge/panel.js
```

Источник истины — прогон на станции, а не текст модели.

## Сборка и выкат

- сборка ARMv7 кладётся в `dist\quasar-bridge-linux-armv7-v<версия>`;
- выкат и откат — `bridge\work\deploy-stage8.ps1 -Step deploy|rollback -Tag v<версия>`;
- версия в бинаре проверяется строкой `v<версия>+<sha>`.

## Инварианты

- Секреты (`secrets.json`, `runtime.env`, ключи, сертификаты) — никогда в git, логи и чат.
- `config*.json` не коммитится; в репозитории только `*.example.json`.
- Одна задача — один проверяемый результат и один коммит.
- Push и теги — только по явному «да» оператора.
