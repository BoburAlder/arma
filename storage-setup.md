# Настройка Supabase Storage для материалов

После создания таблицы `materials` нужно настроить Storage bucket для хранения PDF файлов.

## Шаг 1: Создание Storage Bucket

1. Откройте Supabase Dashboard
2. Перейдите в **Storage**
3. Нажмите **New bucket**
4. Заполните:
   - **Name**: `materials`
   - **Public bucket**: ❌ (не публичный)
5. Нажмите **Create bucket**

## Шаг 2: Настройка политик доступа

После создания bucket, перейдите в **Policies** и создайте следующие политики:

### Политика для загрузки (INSERT)

```sql
CREATE POLICY "Users can upload own materials"
ON storage.objects FOR INSERT
WITH CHECK (
  bucket_id = 'materials' 
  AND auth.uid()::text = (storage.foldername(name))[1]
);
```

### Политика для просмотра (SELECT)

```sql
CREATE POLICY "Users can view own materials"
ON storage.objects FOR SELECT
USING (
  bucket_id = 'materials' 
  AND auth.uid()::text = (storage.foldername(name))[1]
);
```

### Политика для удаления (DELETE)

```sql
CREATE POLICY "Users can delete own materials"
ON storage.objects FOR DELETE
USING (
  bucket_id = 'materials' 
  AND auth.uid()::text = (storage.foldername(name))[1]
);
```

## Альтернативный способ через SQL Editor

Вы можете выполнить все команды через SQL Editor:

```sql
-- Создание bucket (если еще не создан)
INSERT INTO storage.buckets (id, name, public)
VALUES ('materials', 'materials', false)
ON CONFLICT (id) DO NOTHING;

-- Политики доступа
CREATE POLICY "Users can upload own materials"
ON storage.objects FOR INSERT
WITH CHECK (
  bucket_id = 'materials' 
  AND auth.uid()::text = (storage.foldername(name))[1]
);

CREATE POLICY "Users can view own materials"
ON storage.objects FOR SELECT
USING (
  bucket_id = 'materials' 
  AND auth.uid()::text = (storage.foldername(name))[1]
);

CREATE POLICY "Users can delete own materials"
ON storage.objects FOR DELETE
USING (
  bucket_id = 'materials' 
  AND auth.uid()::text = (storage.foldername(name))[1]
);
```

## Проверка

После настройки попробуйте загрузить PDF файл через форму `/dashboard/upload`. Если всё настроено правильно, файл должен загрузиться и появиться в списке материалов.

