# 🔧 Пошаговое исправление OAuth "no_code"

## ✅ Шаг 1: Исправьте опечатку в Google Cloud Console

В **Authorized redirect URIs** должно быть:

```
https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
```

**НЕ** `lsintq` (с опечаткой), а **`lslntq`** (правильно).

1. Откройте Google Cloud Console
2. Найдите ваш OAuth 2.0 Client ID
3. Исправьте URL в **Authorized redirect URIs**
4. **Сохраните изменения**

## ✅ Шаг 2: Проверьте настройки в Supabase Dashboard

1. **Settings** → **Authentication** → **URL Configuration**:
   - **Site URL**: `http://localhost:3000` (без слеша)
   - **Redirect URLs**: добавьте:
     ```
     http://localhost:3000/auth/callback
     ```

2. **Authentication** → **Providers** → **Google**:
   - Переключатель **ВКЛЮЧЕН**
   - Если используете свой Client ID/Secret - они должны быть заполнены
   - **Сохраните**

## ✅ Шаг 3: Очистите и перезапустите

1. **Очистите cookies** для localhost:
   - Chrome: F12 → Application → Cookies → localhost → Delete All
   - Или используйте режим инкогнито

2. **Перезапустите dev сервер**:
   ```bash
   # В терминале нажмите Ctrl+C
   npm run dev
   ```

3. **Попробуйте войти снова**

## ✅ Шаг 4: Проверьте логи

После попытки входа:

1. **В терминале** (где запущен `npm run dev`) должны быть логи:
   ```
   🔵 Callback received:
     Full URL: http://localhost:3000/auth/callback
     Code: ✓ PRESENT или ✗ MISSING
   ```

2. **В консоли браузера** (F12 → Console) после нажатия кнопки должно быть:
   ```
   🔵 Starting Google OAuth...
   📍 Redirecting to: https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?...
   ```

## 🔍 Проверка flow

После нажатия "Sign in with Google" следите за адресной строкой:

✅ **Правильный flow:**
1. `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&...`
2. `https://accounts.google.com/...`
3. `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback?code=...`
4. `http://localhost:3000/auth/callback?code=...`
5. `http://localhost:3000/dashboard` ✅

❌ **Неправильный flow:**
1. `https://accounts.google.com/...`
2. `http://localhost:3000/auth/callback` ← БЕЗ КОДА!

Если видите неправильный flow - проблема в настройках Google Cloud Console.

## 📋 После исправления

Если все настроено правильно, вы должны:
1. Увидеть редирект на Supabase (`https://lslntqdpmpivcqjuhnwj.supabase.co/...`)
2. Увидеть редирект на Google (`https://accounts.google.com/...`)
3. Увидеть редирект обратно на Supabase с кодом
4. Увидеть редирект на ваш callback с кодом
5. Успешно войти в систему

