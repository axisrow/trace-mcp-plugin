# Контракт вызова `benchmark`

Общий для `trace-mcp-install` (первый замер) и `trace-mcp-measure`
(повторный). Меняя команду или список полей, правь этот файл, а не копию в
SKILL.md.

## Команда

```bash
npx trace-mcp benchmark . --format json
```

`--format json` обязателен: числа берутся из полей ответа, а не парсингом
текстовой таблицы.

## Поля результата

Показываются пользователю:

- `totals.reduction_pct` — итоговый процент экономии
- `totals.reduction_stats.stddev` — разброс (±)
- `index_stats.files`, `index_stats.symbols` — объём индекса

Методологические — забирать всегда, обоим скиллам; они же идут в снапшот
памяти (см. `memory-format.md`):

- `accuracy.chars_per_token`
- `accuracy.tokenizer_calibrated`
- `accuracy.samples`
- `seed` — из поля `methodology` ответа («Seed: 42»); шаблон baseline
  требует его явно

Без них снапшот в памяти неполон, а повторный замер не отличит реальное
изменение от дрейфа методики: `trace-mcp-measure` сравнивает
`tokenizer_calibrated` и `chars_per_token` baseline с новым прогоном и
обязан предупредить пользователя при расхождении.

## Что это за число

Синтетическая оценка, а не измеренная экономия — так помечено в самом
trace-mcp (`src/analytics/benchmark.ts`: "this is a SYNTHETIC ESTIMATOR,
not a real measurement harness"). Оба скилла обязаны говорить это прямым
текстом и не подавать процент как факт о реальных сессиях. Порядок
величины на продакшн-нагрузках обычно ниже — около 30–60%.
