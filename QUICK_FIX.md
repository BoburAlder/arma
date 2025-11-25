# Быстрое решение проблемы с full_text

## Шаг 1: Проверьте все материалы

Выполните в Supabase SQL Editor:

```sql
SELECT 
    id,
    title,
    CASE 
        WHEN full_text IS NULL THEN 'NULL'
        WHEN full_text = '' THEN 'EMPTY'
        ELSE CONCAT('HAS TEXT (', LENGTH(full_text), ' chars)')
    END as status
FROM materials
ORDER BY created_at DESC;
```

**Скопируйте ID материала**, у которого статус `NULL` или `EMPTY`.

## Шаг 2: Обновите full_text для конкретного материала

1. Откройте страницу материала в браузере
2. Посмотрите на Material ID (он отображается на странице)
3. Или используйте ID из предыдущего запроса

**НЕ используйте буквальный текст "YOUR_ID_HERE"** - это просто пример!

## Шаг 3: Используйте кнопку "Force Update"

На странице материала:
1. Найдите кнопку "Force Update" (серая кнопка)
2. Нажмите на неё
3. Подождите несколько секунд
4. Страница автоматически обновится

## Шаг 4: Проверьте результат

После обновления проверьте снова:

```sql
SELECT 
    id,
    title,
    LENGTH(full_text) as text_length
FROM materials
WHERE id = 'ваш-реальный-id-из-запроса-выше';
```

**ВАЖНО:** Замените `'ваш-реальный-id-из-запроса-выше'` на реальный UUID из первого запроса!

## Альтернатива: Обновите через SQL напрямую

Если кнопка не работает, можно обновить через SQL:

```sql
-- Сначала получите ID из первого запроса выше
-- Затем выполните (замените YOUR_REAL_ID на реальный UUID):

UPDATE materials 
SET full_text = (
    SELECT string_agg(chunk_text, E'\n\n' ORDER BY chunk_index)
    FROM material_embeddings
    WHERE material_id = materials.id
)
WHERE id = 'YOUR_REAL_ID'::uuid
AND user_id = auth.uid()
RETURNING id, title, LENGTH(full_text) as text_length;
```

Это восстановит текст из chunks (если они есть).
