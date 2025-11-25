# Быстрое исправление: добавление колонки context

## Проблема
Ошибка: `Could not find the 'context' column of 'tutor_messages' in the schema cache`

## Решение (2 минуты)

### Шаг 1: Откройте Supabase Dashboard
1. Перейдите на https://supabase.com
2. Войдите в свой проект
3. Откройте **SQL Editor** в левом меню

### Шаг 2: Выполните этот SQL скрипт

Скопируйте и вставьте в SQL Editor:

```sql
-- Добавление поля context в таблицу tutor_messages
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
        
        -- Обновляем существующие записи
        UPDATE tutor_messages SET context = 'chat' WHERE context IS NULL;
    END IF;
END $$;

-- Создаем индекс для быстрого поиска
CREATE INDEX IF NOT EXISTS tutor_messages_context_idx ON tutor_messages(context);
```

### Шаг 3: Нажмите "Run" или Ctrl+Enter

### Шаг 4: Обновите страницу в браузере

После выполнения скрипта обновите страницу с материалом (F5) и попробуйте снова задать вопрос по выделенному тексту.

## Проверка

После выполнения скрипта вы должны увидеть сообщение об успешном выполнении. Если есть ошибки, проверьте:
- Что вы находитесь в правильном проекте Supabase
- Что таблица `tutor_messages` существует
- Что у вас есть права на изменение схемы базы данных

