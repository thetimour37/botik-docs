---
id: D-2026-12-17-temporary-kimi-llm-mode
title: Временный режим LLM — подписка Kimi Code (до 02.01.2027)
date: 2026-12-17
decided_by: Тимур
affects: commands.md
---

# Решение: временный перевод бота на подписку Kimi Code

**Что решили.** С 2026-12-17 бот работает через подписку Kimi Code: `ANTHROPIC_BASE_URL=https://api.kimi.ai/coding/`, `LLM_MODEL=kimi-for-coding`, `LLM_THINKING=disabled`. Режим — только для личного тестирования одним человеком, реальных пользователей нет (правила подписки запрещают боевую автоматизацию).

**Почему временно.** До 02.01.2027 — перед добавлением новых пользователей — перейти на платный API с оплатой за токены: Kimi Open Platform `https://api.moonshot.ai/v1` (OpenAI-совместимый клиент) или Anthropic API.

**Как откатиться на Claude.** Убрать в Railway `ANTHROPIC_BASE_URL`, `LLM_MODEL`, `LLM_THINKING`, вернуть ключ Anthropic и нажать Deploy changes; либо развернуть тег `claude-v2.3.0` (ветка `archive/claude-v2.3.0`).

**Постоянное следствие (не привязано к режиму).** Разбор ответа модели — всегда через `claude_async.response_text()`: у Kimi первым идёт `ThinkingBlock`, и `response.content[0].text` падает с ошибкой.

[← К оглавлению](../README.md)
