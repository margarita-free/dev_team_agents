# Claude Code Agent Templates

Шаблоны агентов и скиллов для Claude Code — команда разработчиков с code review.

## Что здесь

### Агенты (`agents/`)

| Агент | Роль |
|-------|------|
| `coder.md` | Пишет код, отправляет на ревью через SendMessage |
| `security-reviewer.md` | Проверяет безопасность: injection, XSS, хардкод секретов, vibe-coding антипаттерны |
| `logic-reviewer.md` | Проверяет логику: соответствие ТЗ, edge cases, error handling |

### Скиллы (`skills/`)

| Скилл | Команда | Описание |
|-------|---------|----------|
| `dev-team` | `/dev-team` | Координатор команды: бриф → декомпозиция → код → ревью → итог |
| `expert-analysis` | `/expert-analysis` | Экспертный анализ темы: 3 эксперта → принципы → рекомендации |

## Как устроена команда

```
Пользователь → /dev-team → brief.md → Coder
                                          ↕ SendMessage (напрямую)
                               Security Reviewer  Logic Reviewer
                                          ↕
                                     Coder (фиксит)
                                          ↓
                              /dev-team ← итоговый отчёт
```

Кодер и ревьюеры общаются напрямую через `SendMessage` — лид не передаёт сообщения между ними.

## Установка

Скопируйте папки `agents/` и `skills/` в `.claude/` вашего проекта:

```
ваш-проект/
└── .claude/
    ├── agents/
    │   ├── coder.md
    │   ├── security-reviewer.md
    │   └── logic-reviewer.md
    └── skills/
        ├── dev-team/SKILL.md
        └── expert-analysis/SKILL.md
```

Требуется: Claude Code с включённой переменной `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` в `~/.claude/settings.json`.

## Использование

```
/dev-team
Сделай [описание задачи]
```

```
/expert-analysis
[тема для анализа]
```
