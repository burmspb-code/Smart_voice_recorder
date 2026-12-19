---
description: Переключить основную модель между Hy4 flash Free и DeepSeek V4.1 Flash Free
---

Быстрая команда. Выполни ровно шаги 1–4: не читай `docs/workflow.md`, карточки тем и другие документы, не объясняй причины, не предлагай альтернатив, не вызывай `/o/finish`. Коммит делай только по явной просьбе пользователя.

1. Прочитай `model` и `agents.build.model` в `opencode.json` текущего проекта.
2. Если активен `opencode/hy4-flash-free` — замени оба поля на `opencode/deepseek-v4.1-flash-free`; иначе верни `opencode/hy4-flash-free`. Слабые модели агентов, `compaction.buffer` и остальные поля не трогай.
3. В `.opencode/commands/o/*.md` замени `model:` во frontmatter на активный ID; файлы `model-strong.md`, `model-weak.md` и `one-model.md` не трогай. В `AGENTS.md`, `docs/workflow.md`, `КОМАНДЫ.md` замени только ID основной модели; ID слабых моделей и строки про резерв оставь. В `docs/agent-settings.md` обнови колонку «Модель» на активный ID. `_agent-kit` не трогай.
4. Выведи одну строку: активная основная модель. Проверку доступности моделей не делай — она выполняется в `/o/start`.
