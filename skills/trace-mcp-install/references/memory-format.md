# Формат файла памяти для benchmark baseline

Путь: `~/.claude/projects/<encoded-project-path>/memory/trace-mcp-benchmark-baseline.md`

`<encoded-project-path>` — использовать тот же способ кодирования пути, что
и остальная память Claude Code в этом проекте (посмотри соседние файлы в
`memory/`, если они есть, для образца именования).

## Шаблон

```markdown
---
name: trace-mcp-benchmark-baseline
description: Baseline benchmark snapshot for <project name>, due for re-measurement on <YYYY-MM-DD>
metadata:
  type: project
---

Synthetic benchmark captured <YYYY-MM-DD> on <project name>: <reduction_pct>%
estimated reduction (±<stddev>%), <files> files / <symbols> symbols indexed,
seed <seed>.

Methodology: chars_per_token=<chars_per_token>,
tokenizer_calibrated=<tokenizer_calibrated>, samples=<samples>.

**Why:** the number is a synthetic estimate (fixed multipliers vs. real tool
calls), not measured savings. Real savings require A/B comparison over actual
session logs — needs at least 2 sessions with trace-mcp and 2 without.

**How to apply:** on or after <YYYY-MM-DD, +7 days>, run the trace-mcp-measure
skill to compare this baseline against `trace-mcp analytics savings` output.
```

## Правила

- Дата в `description` и в «How to apply» — вычисленная абсолютная дата
  (сегодня + 7 дней), не строка вроде «через неделю». Вычисли её из текущей
  даты, которую тебе даёт системный контекст.
- Все числа берутся из реального JSON-ответа `benchmark`, не из памяти
  агента о похожих прогонах — не выдумывай значения.
- Если файл `trace-mcp-benchmark-baseline.md` для этого проекта уже
  существует (повторная установка/повторный прогон) — перезапиши его
  целиком новым снапшотом, не накапливай историю в одном файле. Историю
  сравнений ведёт `trace-mcp-measure`, не этот файл.
- После записи файла добавь (или обнови, если уже есть) одну строку в
  `MEMORY.md` того же проекта:
  ```
  - [trace-mcp benchmark baseline](trace-mcp-benchmark-baseline.md) — synthetic estimate captured <YYYY-MM-DD>, re-measure due <YYYY-MM-DD+7>
  ```
