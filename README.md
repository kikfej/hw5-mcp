# ДЗ 5. Аудитории клубов

[Отчёт с запросами и ответами](report.md) · [Код поиска](starter/tools.py) · [Регистрация инструмента](starter/server.py)

Сервер ищет аудиторию по полю `club_id` в [расписании](starter/schedule.json). Регистр важен.

## Запуск в PowerShell

```powershell
cd starter
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
.\.venv\Scripts\python.exe server.py
```

Для запуска использовал Python 3.14. Запросы из отчёта можно выполнить во втором терминале в Bash. Адрес сервера — `http://127.0.0.1:8000/mcp`.

[Условие и критерии сдачи](https://github.com/Nikfilk2030/missing_semester_hse_cs/tree/main/2026/amcs/year_1/hw_5)
