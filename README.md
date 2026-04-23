# Devin Skills — Everything Claude Code (adapted)

Набор **Devin-скиллов** (`.agents/skills/`), адаптированных из плагина
[worldflowai/everything-claude-code](https://github.com/worldflowai/everything-claude-code)
(оригинальный автор — [affaan-m](https://github.com/affaan-m/everything-claude-code)).

Скиллы следуют открытому [Agent Skills standard](https://github.com/anthropics/skills) —
формат `SKILL.md` с YAML-frontmatter, поэтому работают не только в Devin, но и в других
совместимых AI-coding-инструментах.

## Как это работает

Devin автоматически обнаруживает скиллы в подключённых репозиториях и активирует
подходящий, когда задача соответствует описанию (`description` во frontmatter), либо когда
скилл упоминают через `@skills:<name>` в промпте.

Подробнее про скиллы Devin: <https://docs.devin.ai/product-guides/skills>.

## Установка в ваш проект

Два варианта:

### 1) Подключить как submodule
```bash
git submodule add https://github.com/doris1372/devin-skills-everything-claude-code .agents/skills-ecc
```
(Devin ищет рекурсивно, поэтому вложенная папка скиллов тоже будет найдена.)

### 2) Скопировать только нужные скиллы
```bash
cp -r .agents/skills/<skill-name> <your-repo>/.agents/skills/
```

## Каталог скиллов

| Скилл | Когда активируется |
|---|---|
| [`coding-standards`](.agents/skills/coding-standards/SKILL.md) | Общие правила чистого кода TS/JS/React/Node (именование, иммутабельность, обработка ошибок, async/await, типы). |
| [`backend-patterns`](.agents/skills/backend-patterns/SKILL.md) | Дизайн API, работа с БД, кэширование, Node/Express/Next.js API routes. |
| [`frontend-patterns`](.agents/skills/frontend-patterns/SKILL.md) | React/Next.js компоненты, state management, производительность, UI. |
| [`tdd-workflow`](.agents/skills/tdd-workflow/SKILL.md) | При добавлении фичи, фиксе бага или рефакторинге — TDD c 80%+ покрытия (unit/integration/E2E). |
| [`security-review`](.agents/skills/security-review/SKILL.md) | При работе с аутентификацией, пользовательским вводом, секретами, платежами, внешними API. |
| [`verification-loop`](.agents/skills/verification-loop/SKILL.md) | Перед открытием PR: build → types → lint → tests → security scan → diff review. |
| [`eval-harness`](.agents/skills/eval-harness/SKILL.md) | Eval-driven development для AI/LLM-фич (capability/regression/behavioral evals, pass@k). |
| [`project-guidelines-example`](.agents/skills/project-guidelines-example/SKILL.md) | Шаблон project-specific скилла — архитектура, структура, тесты, деплой. |

## Что не перенесено из оригинала

Скиллы `continuous-learning` и `strategic-compact` из исходного плагина завязаны на
Claude Code hooks (`Stop`, `PreToolUse`) и не имеют прямого эквивалента в Devin.
Похожая функциональность в Devin реализована нативно — Devin сам предлагает создать/обновить
SKILL.md через PR, когда учится новому в сессии (см.
["Devin Suggests Skills Automatically"](https://docs.devin.ai/product-guides/skills#devin-suggests-skills-automatically)).

Также не перенесены Claude-Code-специфичные компоненты оригинального плагина:
`agents/`, `commands/` (slash-commands), `hooks/`, `rules/`, `mcp-configs/`, `scripts/`.
При необходимости они доступны в [оригинальном репозитории](https://github.com/worldflowai/everything-claude-code).

## Лицензия

MIT — как и у оригинального плагина. Ссылка на авторов сохранена в каждом скилле.
