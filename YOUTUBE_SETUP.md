# YouTube Support Setup

## Шаги для добавления поддержки YouTube

### 1. Установка пакета

Выполните в терминале:

```bash
npm install youtube-transcript
```

### 2. Обновление базы данных

Выполните SQL скрипт `add-youtube-support.sql` в Supabase SQL Editor:

1. Откройте [Supabase Dashboard](https://supabase.com/dashboard)
2. Выберите ваш проект
3. Перейдите в SQL Editor
4. Откройте файл `add-youtube-support.sql`
5. Скопируйте весь SQL код
6. Вставьте в SQL Editor
7. Нажмите "Run"

Этот скрипт добавит:
- Поле `type` (по умолчанию 'pdf', может быть 'youtube')
- Поле `source` (для хранения YouTube URL)
- Индекс для быстрого поиска по типу

### 3. Готово!

Теперь вы можете:
- На странице `/dashboard/upload` выбрать режим "Add YouTube Video"
- Ввести ссылку на YouTube видео
- Обработать видео с помощью AI (получит транскрипт и создаст summary, notes, flashcards)
- Просматривать видео на странице материала

**Важно:** Видео должно иметь доступные субтитры/капсы для работы транскрипта.

