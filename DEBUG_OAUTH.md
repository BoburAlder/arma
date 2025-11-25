# 🔍 Отладка OAuth "no_code"

## Шаг 1: Проверьте, что происходит в браузере

1. Откройте консоль браузера (F12 → Console)
2. Нажмите "Sign in with Google"
3. **Следите за адресной строкой** - куда вас перенаправляет?

### ✅ Правильный flow:
```
1. http://localhost:3000/login
2. https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&...
3. https://accounts.google.com/...
4. https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback?code=...
5. http://localhost:3000/auth/callback?code=...
6. http://localhost:3000/dashboard
```

### ❌ Неправильный flow (ваш случай):
```
1. http://localhost:3000/login
2. https://accounts.google.com/...
3. http://localhost:3000/auth/callback  ← БЕЗ КОДА!
```

## Шаг 2: Проверьте настройки в Google Cloud Console

**КРИТИЧЕСКИ ВАЖНО:**

1. Откройте [Google Cloud Console](https://console.cloud.google.com)
2. Выберите ваш проект
3. **APIs & Services** → **Credentials**
4. Найдите ваш **OAuth 2.0 Client ID**
5. Нажмите на него для редактирования
6. В разделе **Authorized redirect URIs** должно быть **ТОЛЬКО**:

   ```
   https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
   ```

   ❌ **УДАЛИТЕ ВСЕ:**
   - `http://localhost:3000/auth/callback`
   - `http://localhost:3000/*`
   - Любые другие локальные URLs

7. **Сохраните изменения**

## Шаг 3: Проверьте настройки в Supabase

1. **Settings** → **Authentication** → **URL Configuration**:
   - **Site URL**: `http://localhost:3000` (без слеша)
   - **Redirect URLs**: добавьте:
     ```
     http://localhost:3000/auth/callback
     ```

2. **Authentication** → **Providers** → **Google**:
   - Переключатель **ВКЛЮЧЕН**
   - Если используете свой Client ID/Secret - они должны быть заполнены

## Шаг 4: Проверьте логи в терминале

После попытки входа посмотрите в терминале, где запущен `npm run dev`. Должны быть логи:

```
🔵 Callback received:
  Full URL: http://localhost:3000/auth/callback?code=...
  Code: ✓ PRESENT
```

Или если нет кода:

```
🔵 Callback received:
  Full URL: http://localhost:3000/auth/callback
  Code: ✗ MISSING
  🍪 All cookies: [...]
  📋 Session check: {...}
```

## Шаг 5: Если используете тестовый режим Supabase

Если вы **НЕ** заполнили Client ID и Client Secret в Supabase (используете тестовый режим):

1. В Supabase Dashboard: **Authentication** → **Providers** → **Google**
2. Убедитесь, что переключатель **ВКЛЮЧЕН**
3. Оставьте Client ID и Client Secret **ПУСТЫМИ**
4. Сохраните

В тестовом режиме Supabase использует свои credentials, и настройки в Google Cloud Console не нужны.

## Шаг 6: После исправления

1. **Очистите cookies** для localhost в браузере:
   - Chrome: F12 → Application → Cookies → localhost → Delete All
   - Firefox: F12 → Storage → Cookies → localhost → Delete All
2. **Перезапустите dev сервер**:
   ```bash
   # Ctrl+C
   npm run dev
   ```
3. **Попробуйте войти снова**

## Если все еще не работает

Пришлите:
1. Что выводится в консоли браузера (F12 → Console)
2. Что выводится в терминале (где запущен `npm run dev`)
3. Скриншот настроек в Google Cloud Console (Authorized redirect URIs)
4. Скриншот настроек в Supabase (URL Configuration и Google Provider)

