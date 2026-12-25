# Карта инфраструктуры — botik

Собрана из `registry.yaml`. Общий уровень — только крупные блоки.  

```mermaid
graph LR
  repo_botik["repo-botik<br/>GitHub: botik"]
  repo_docs["repo-botik-docs<br/>GitHub: botik-docs"]
  railway["railway-botik<br/>Railway"]
  db["db-botik-pg<br/>PostgreSQL"]
  bot["bot-anastasia<br/>Telegram: Анастасия"]
  kimi["api-kimi-code<br/>Kimi Code API"]
  claude["api-anthropic<br/>Claude API (архив)"]
  groq["api-groq<br/>Groq Whisper"]
  jarvis["jarvis<br/>AI-ассистент"]
  bot_jarvis["bot-jarvis<br/>Telegram: @ameripresso_jarvis_bot"]

  repo_botik -- "push → автодеплой" --> railway
  railway --> db
  railway --> bot
  bot --> kimi
  bot -. "откат (архив)" .-> claude
  bot --> groq
  bot --> db
  jarvis -- "deploy key, запись" --> repo_docs
  bot_jarvis --> jarvis
```

`repo-botik-docs` не подключён к деплою — используется отдельно для планирования (см. `AGENTS.md`), связи с `railway-botik` нет. `jarvis` — внешний относительно инфраструктуры `botik` AI-ассистент, подключён только к `repo-botik-docs` (запись через deploy key).

Обновлено 2026-10-14 (итерация 8): структура блоков не изменилась; у `railway-botik` новая зависимость сборки — matplotlib (графики недельного резюме), новых переменных окружения нет.

Обновлено 2026-10-14 (итерация 11, переключение): структура блоков не изменилась. `bot-anastasia` работает на новой логике (режим 2) с планировщиком v2 (раз в минуту: срок Блока 2, утро, вечер, сессии, суббота, месячный срез); старая логика и её задачи планировщика остаются до массового перевода (`/resetv2 all`) и для служебного режима 1. Меню команд по умолчанию — режима 2, когда не осталось пользователей `flow_version=1`. Новых переменных окружения и сервисов нет.

Обновлено 2026-10-17 (v2.3.0): добавлен сервис `api-groq` — распознавание голосовых; у `railway-botik` новая переменная `GROQ_API_KEY`.

Обновлено 2026-12-17 (v2.4.1): `api-anthropic` переведён в архив (сохранён для отката), добавлен `api-kimi-code` — временная генерация ответов через подписку Kimi Code (`ANTHROPIC_BASE_URL`, `LLM_MODEL`, `LLM_THINKING`). До 2027-01-02 запланирован переход на платный API перед добавлением реальных пользователей.

Обновлено 2026-12-22 (v2.4.2, BOT-82): структура блоков, связи и переменные окружения не изменились; изменена только кризисная логика режима 2 в коде бота.

Обновлено 2026-12-25: решение от 2026-12-17 о временном режиме Kimi отменено и удалено — `api-kimi-code` остаётся текущим активным LLM-провайдером без фиксированной даты перехода на платный API; `api-anthropic` сохранён в `status: archived`. Структура блоков и переменные окружения не менялись.
