# Flask Archive

Эта папка содержит все файлы, связанные с Flask интеграцией для веб-хостинга.

## Содержимое:

- `web.py` - Flask приложение с интеграцией aiogram бота
- `templates/` - HTML шаблоны для веб-интерфейса
- `Procfile` - конфигурация для Heroku/Railway
- `render.yaml` - конфигурация для Render
- `README_DEPLOY.md` - инструкции по деплою
- `check_env.py` - скрипт проверки переменных окружения
- `test_bot.py` - тест подключения к Telegram

## Как восстановить Flask интеграцию:

1. Скопируйте файлы обратно в корень проекта:
   ```bash
   cp flask_archive/web.py .
   cp -r flask_archive/templates/ .
   cp flask_archive/Procfile .
   cp flask_archive/render.yaml .
   cp flask_archive/README_DEPLOY.md .
   cp flask_archive/check_env.py .
   cp flask_archive/test_bot.py .
   ```

2. Добавьте Flask зависимости в requirements.txt:
   ```
   Flask==3.0.0
   gunicorn==21.2.0
   ```

3. Запустите Flask версию:
   ```bash
   python web.py
   ```

## Удаление Flask интеграции:

Если хотите полностью удалить Flask интеграцию:
```bash
rm -rf flask_archive/
```

---
**Дата архивирования:** $(date)
**Причина:** Деактивация Flask интеграции по запросу пользователя

