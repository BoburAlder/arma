# Диагностика проблемы с full_text

## Шаг 1: Проверьте наличие поля в БД

Выполните в Supabase SQL Editor скрипт `check-full-text-column.sql`:

```sql
-- Проверяем, существует ли поле full_text
SELECT 
    column_name, 
    data_type, 
    is_nullable
FROM information_schema.columns 
WHERE table_name = 'materials' 
AND column_name = 'full_text';
```

**Ожидаемый результат:** Должна вернуться одна строка с `column_name = 'full_text'`

**Если результат пустой:** Поле не существует, нужно выполнить миграцию:
```sql
ALTER TABLE materials 
ADD COLUMN IF NOT EXISTS full_text TEXT;
```

## Шаг 2: Проверьте данные

```sql
SELECT 
    id,
    title,
    CASE 
        WHEN full_text IS NULL THEN 'NULL'
        WHEN full_text = '' THEN 'EMPTY'
        ELSE CONCAT('HAS TEXT (', LENGTH(full_text), ' chars)')
    END as full_text_status
FROM materials
LIMIT 10;
```

## Шаг 3: Проверьте RLS политики

```sql
SELECT 
    policyname,
    cmd,
    qual,
    with_check
FROM pg_policies 
WHERE tablename = 'materials' 
AND cmd = 'UPDATE';
```

**Должна быть политика для UPDATE**, например:
```sql
CREATE POLICY "Users can update own materials"
  ON materials FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);
```

## Шаг 4: Проверьте консоль браузера

1. Откройте DevTools (F12)
2. Перейдите на вкладку Console
3. Обновите страницу материала
4. Посмотрите логи:
   - `Material X: full_text is present (Y chars)` - текст есть
   - `Material X: full_text is NULL or EMPTY` - текст отсутствует
   - Ошибки с деталями

## Шаг 5: Попробуйте обновить вручную

Если кнопка "Update Document Text" не работает, попробуйте выполнить SQL напрямую:

```sql
-- Для тестирования: обновите full_text вручную для одного материала
UPDATE materials 
SET full_text = 'Test text'
WHERE id = 'your-material-id-here'
AND user_id = auth.uid();
```

Если это работает, значит проблема в коде обновления.
Если не работает, значит проблема в RLS политиках.

## Возможные проблемы и решения:

### Проблема 1: Поле full_text не существует
**Решение:** Выполните миграцию `add-full-text-column.sql`

### Проблема 2: RLS политика блокирует UPDATE
**Решение:** Проверьте и создайте политику для UPDATE:
```sql
CREATE POLICY "Users can update own materials"
  ON materials FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);
```

### Проблема 3: Текст не извлекается из PDF
**Решение:** Проверьте:
- Файл существует в Storage
- Права доступа к Storage
- Логи сервера при обработке

### Проблема 4: Нормализация удаляет весь текст
**Решение:** Код автоматически использует оригинальный текст, если нормализация удалила слишком много


