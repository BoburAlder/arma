# Исправление ошибки "new row violates row-level security policy"

Эта ошибка возникает, когда политики RLS (Row Level Security) блокируют вставку данных в таблицу `materials`.

## Решение

### Шаг 1: Выполните SQL скрипт

1. Откройте [Supabase Dashboard](https://supabase.com/dashboard)
2. Выберите ваш проект
3. Перейдите в **SQL Editor** (левое меню)
4. Откройте файл `fix-rls-policies.sql` из проекта
5. Скопируйте весь SQL код
6. Вставьте в SQL Editor
7. Нажмите **Run** (или F5)

Этот скрипт:
- Удалит старые политики (если они есть)
- Создаст правильные политики для таблицы `materials`
- Убедится, что RLS включен

### Шаг 2: Проверьте политики Storage

Также убедитесь, что политики для Storage bucket настроены:

1. Выполните SQL из файла `storage-setup.sql` (если еще не выполняли)
2. Или проверьте вручную:
   - Перейдите в **Storage** → **materials** bucket
   - Откройте вкладку **Policies**
   - Должны быть 3 политики:
     - "Users can upload own materials" (INSERT)
     - "Users can view own materials" (SELECT)
     - "Users can delete own materials" (DELETE)

### Шаг 3: Проверьте авторизацию

Убедитесь, что вы авторизованы:

1. Войдите в систему через `/login`
2. Проверьте, что вы видите dashboard
3. Попробуйте загрузить PDF снова

## Если проблема остаётся

### Проверка 1: Политики созданы правильно?

Выполните в SQL Editor:

```sql
-- Проверить политики для таблицы materials
SELECT 
  schemaname,
  tablename,
  policyname,
  permissive,
  roles,
  cmd,
  qual,
  with_check
FROM pg_policies 
WHERE tablename = 'materials';
```

Должны быть видны 4 политики (SELECT, INSERT, UPDATE, DELETE).

### Проверка 2: RLS включен?

```sql
-- Проверить, включен ли RLS
SELECT tablename, rowsecurity 
FROM pg_tables 
WHERE schemaname = 'public' 
  AND tablename = 'materials';
```

`rowsecurity` должен быть `true`.

### Проверка 3: Пользователь авторизован?

В консоли браузера (F12) выполните:

```javascript
// Проверить текущего пользователя
const { data: { user } } = await supabase.auth.getUser();
console.log('User:', user);
```

Если `user` равен `null`, нужно войти в систему.

## Альтернативное решение (временно)

Если ничего не помогает, можно временно отключить RLS для тестирования (НЕ рекомендуется для продакшена):

```sql
-- ВРЕМЕННО отключить RLS (только для тестирования!)
ALTER TABLE materials DISABLE ROW LEVEL SECURITY;
```

**⚠️ ВАЖНО:** После тестирования обязательно включите RLS обратно и создайте правильные политики!

## Частые причины ошибки

1. ❌ Политики не созданы
2. ❌ Политики созданы с неправильными условиями
3. ❌ Пользователь не авторизован (`auth.uid()` возвращает `null`)
4. ❌ RLS включен, но политики отсутствуют (блокирует все операции)

## После исправления

После выполнения `fix-rls-policies.sql`:

1. Обновите страницу загрузки (`/dashboard/upload`)
2. Попробуйте загрузить PDF снова
3. Если ошибка остаётся, проверьте консоль браузера на другие ошибки

