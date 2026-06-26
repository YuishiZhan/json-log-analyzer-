# 📊 JSON Log Analyzer

Анализатор логов с экспортом в JSON.

## 🚀 Возможности
- Подсчёт неудачных попыток по IP
- Генерация отчёта в формате JSON
- Автоматическое определение подозрительных IP

## 📊 Пример вывода
```json
{
  "report_date": "2026-06-26 16:35:55",
  "total_events": 10,
  "total_suspicious": 1,
  "suspicious_ips": [
    {"ip": "5.5.5.5", "failed_attempts": 4, "status": "monitor"}
  ]
}
