# Исправление проблемы с кодировкой текста

## Проблема
Текст отображается как "Èíôîðìàòèêà" вместо "Информатика" - это проблема неправильной кодировки.

## Решение

### Шаг 1: Установите iconv-lite

Выполните в терминале:
```bash
npm install iconv-lite
```

### Шаг 2: Переобработайте материалы

Для каждого материала с неправильной кодировкой:

1. Откройте страницу материала
2. Нажмите кнопку **"Force Update"** (серая кнопка)
3. Это переизвлечет текст из PDF с правильной кодировкой

### Шаг 3: Альтернатива - через SQL (если есть chunks)

Если у материалов есть chunks в `material_embeddings`, можно восстановить текст из них:

```sql
UPDATE materials
SET full_text = (
    SELECT string_agg(chunk_text, E'\n\n' ORDER BY chunk_index)
    FROM material_embeddings
    WHERE material_embeddings.material_id = materials.id
)
WHERE full_text IS NOT NULL
AND full_text LIKE '%È%'
AND EXISTS (
    SELECT 1 
    FROM material_embeddings 
    WHERE material_embeddings.material_id = materials.id
);
```

## Что было исправлено в коде:

1. **Функция `extractTextFromPDF`** - теперь автоматически определяет и исправляет проблемы с кодировкой
2. **Функция `normalizeText`** - добавлена функция `fixEncoding` для исправления кодировки
3. **Все функции обновления** - `updateFullText` и `forceUpdateFullText` также исправляют кодировку

## Проверка:

После переобработки проверьте:
```sql
SELECT 
    id,
    title,
    CASE 
        WHEN full_text LIKE '%È%' THEN 'STILL HAS ENCODING ISSUE'
        WHEN full_text LIKE '%Информатика%' OR full_text LIKE '%информатика%' THEN 'FIXED'
        ELSE 'CHECK'
    END as status
FROM materials
WHERE full_text IS NOT NULL;
```

Должно показать "FIXED" для всех материалов.


