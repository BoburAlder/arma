# Настройка Supabase Storage для загрузки PDF

Ошибка "Bucket not found" означает, что в Supabase Storage не создан bucket с именем `materials`. 

## Шаг 1: Создание Storage Bucket

1. Откройте [Supabase Dashboard](https://supabase.com/dashboard)
2. Выберите ваш проект
3. В левом меню нажмите **Storage** (иконка папки)
4. Нажмите кнопку **New bucket** (или **Create bucket**)
5. Заполните форму:
   - **Name**: `materials` (обязательно именно это имя!)
   - **Public bucket**: ❌ **НЕ** отмечайте (bucket должен быть приватным)
6. Нажмите **Create bucket**

## Шаг 2: Настройка политик доступа (RLS)

После создания bucket нужно настроить политики безопасности, чтобы пользователи могли загружать и просматривать только свои файлы.

### Способ 1: Через SQL Editor (рекомендуется)

1. В Supabase Dashboard перейдите в **SQL Editor**
2. Создайте новый запрос
3. Скопируйте и выполните следующий SQL:

```sql
-- Политика для загрузки файлов (INSERT)
CREATE POLICY "Users can upload own materials"
ON storage.objects FOR INSERT
WITH CHECK (
  bucket_id = 'materials' 
  AND auth.uid()::text = (storage.foldername(name))[1]
);

-- Политика для просмотра файлов (SELECT)
CREATE POLICY "Users can view own materials"
ON storage.objects FOR SELECT
USING (
  bucket_id = 'materials' 
  AND auth.uid()::text = (storage.foldername(name))[1]
);

-- Политика для удаления файлов (DELETE)
CREATE POLICY "Users can delete own materials"
ON storage.objects FOR DELETE
USING (
  bucket_id = 'materials' 
  AND auth.uid()::text = (storage.foldername(name))[1]
);
```

### Способ 2: Через Storage UI

1. Перейдите в **Storage** → **materials** bucket
2. Откройте вкладку **Policies**
3. Нажмите **New Policy**
4. Для каждой операции (INSERT, SELECT, DELETE) создайте политику:

**Для INSERT:**
- Policy name: `Users can upload own materials`
- Allowed operation: `INSERT`
- Policy definition:
```sql
bucket_id = 'materials' 
AND auth.uid()::text = (storage.foldername(name))[1]
```

**Для SELECT:**
- Policy name: `Users can view own materials`
- Allowed operation: `SELECT`
- Policy definition:
```sql
bucket_id = 'materials' 
AND auth.uid()::text = (storage.foldername(name))[1]
```

**Для DELETE:**
- Policy name: `Users can delete own materials`
- Allowed operation: `DELETE`
- Policy definition:
```sql
bucket_id = 'materials' 
AND auth.uid()::text = (storage.foldername(name))[1]
```

## Проверка

После создания bucket и политик:

1. Вернитесь на страницу загрузки PDF (`/dashboard/upload`)
2. Попробуйте загрузить PDF файл
3. Если всё настроено правильно, файл должен загрузиться успешно

## Важные моменты

- ✅ Bucket должен называться именно `materials` (без кавычек)
- ✅ Bucket должен быть **приватным** (не публичным)
- ✅ Политики RLS должны быть включены для безопасности
- ✅ Каждый пользователь может видеть и загружать только свои файлы (файлы хранятся в папке с ID пользователя)

## Если всё ещё не работает

1. Проверьте, что bucket создан с правильным именем
2. Убедитесь, что политики созданы и активны
3. Проверьте консоль браузера на наличие других ошибок
4. Убедитесь, что вы авторизованы в системе

