# Настройка колонки context в tutor_messages

## Проблема
Если вы видите ошибку: `Could not find the 'context' column of 'tutor_messages' in the schema cache`, это означает, что колонка `context` не была добавлена в таблицу `tutor_messages`.

## Решение

1. Откройте Supabase Dashboard
2. Перейдите в SQL Editor
3. Выполните скрипт из файла `add-context-to-tutor-messages.sql`

Или скопируйте и выполните этот SQL:

```sql
-- Добавление поля context в таблицу tutor_messages
-- Проверяем, существует ли колонка, и добавляем её если нет
DO $$ 
BEGIN
    IF NOT EXISTS (
        SELECT 1 
        FROM information_schema.columns 
        WHERE table_name = 'tutor_messages' 
        AND column_name = 'context'
    ) THEN
        ALTER TABLE tutor_messages 
        ADD COLUMN context TEXT DEFAULT 'chat' CHECK (context IN ('chat', 'selection'));
        
        -- Обновляем существующие записи, устанавливая значение по умолчанию
        UPDATE tutor_messages SET context = 'chat' WHERE context IS NULL;
    END IF;
END $$;

-- Создаем индекс для быстрого поиска по context
CREATE INDEX IF NOT EXISTS tutor_messages_context_idx ON tutor_messages(context);
```

## Что делает скрипт

1. Проверяет, существует ли колонка `context`
2. Если не существует, добавляет колонку с:
   - Тип: TEXT
   - Значение по умолчанию: 'chat'
   - Ограничение: только 'chat' или 'selection'
3. Обновляет существующие записи, устанавливая 'chat' как значение по умолчанию
4. Создает индекс для быстрого поиска

## После выполнения

После выполнения скрипта функция "Ask AI about this" для выделенного текста должна работать корректно.

