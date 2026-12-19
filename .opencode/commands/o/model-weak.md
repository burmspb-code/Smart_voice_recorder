---
description: Переключить слабую модель: GLM-4.7-Flash ↔ DeepSeek V4.1 Flash Free (Token Harbor, нужен VPN)
---

Быстрая команда. Выполни ровно шаги 1–4: не читай `docs/workflow.md`, карточки тем и другие документы, не объясняй причины, не предлагай альтернатив, не вызывай `/o/finish`. Коммит делай только по явной просьбе пользователя.

1. Прочитай `model` и четыре поля `agents.interviewer.model`, `agents.finisher.model`, `agents.session_compactor.model`, `agents.compaction.model` в `opencode.json` текущего проекта.
2. Если все четыре равны `model` (режим `/o/one-model`) — ничего не меняй, выведи одну строку «активна одна модель — сначала /o/one-model» и заверши. Иначе: если активна `zai/glm-4.7-flash` — замени все четыре на `tokenharbor/deepseek-v4.1-flash:free`; если активна `tokenharbor/deepseek-v4.1-flash:free` — верни `zai/glm-4.7-flash`. Перед переключением на Token Harbor убедись, что VPN включён: без него API вернёт `403 region_blocked`. Поля `model`, `agents.build.model`, `compaction.buffer` не трогай.
3. В `.opencode/commands/o/*.md` замени `model:` во frontmatter с одного ID на другой; файлы `model-strong.md`, `model-weak.md` и `one-model.md` не трогай. В `AGENTS.md`, `docs/workflow.md`, `КОМАНДЫ.md` замени только ID слабой модели; ID основной модели и строки про резерв оставь. В `docs/agent-settings.md` обнови колонку «Модель» на активный ID. `_agent-kit` не трогай.
4. Выведи одну строку: активная слабая модель. Проверку доступности моделей не делай — она выполняется в `/o/start`.
