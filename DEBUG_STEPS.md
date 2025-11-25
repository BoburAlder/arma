# 🔍 Отладка OAuth - пошаговая инструкция

## Проблема
Callback приходит без кода. Google перенаправляет напрямую на наш callback, минуя Supabase.

## Шаг 1: Проверьте логи в терминале

После попытки входа в терминале должны быть логи:
```
🔵 Callback received:
  Full URL: http://localhost:3000/auth/callback
  Code: ✗ MISSING
```

**Пришлите полные логи из терминала** (все строки, начинающиеся с 🔵).

## Шаг 2: Проверьте консоль браузера

1. Откройте консоль браузера (F12 → Console)
2. Очистите консоль (Ctrl+L или кнопка очистки)
3. Нажмите "Sign in with Google"
4. Посмотрите, что выводится в консоли

**Должно быть:**
```
🔵 Starting Google OAuth...
📍 Current origin: http://localhost:3000
📍 Redirect URL: http://localhost:3000/auth/callback
🔵 OAuth config: {...}
📦 OAuth Response: {...}
✅ Redirecting to: https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?...
```

**Если вы видите редирект на Supabase URL - это правильно!**

**Если вы НЕ видите редирект на Supabase URL - проблема в коде или настройках Supabase.**

## Шаг 3: Проверьте адресную строку

После нажатия "Sign in with Google" следите за адресной строкой:

✅ **Правильный flow:**
1. `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&redirect_to=http://localhost:3000/auth/callback`
2. `https://accounts.google.com/...`
3. `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback?code=...`
4. `http://localhost:3000/auth/callback?code=...`
5. `http://localhost:3000/dashboard` ✅

❌ **Неправильный flow (ваш случай):**
1. `https://accounts.google.com/...`
2. `http://localhost:3000/auth/callback` ← БЕЗ КОДА!

## Шаг 4: Проверьте Google Cloud Console

1. Откройте Google Cloud Console
2. Найдите ваш OAuth 2.0 Client ID
3. Проверьте **Authorized redirect URIs**:
   - Должно быть: `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback`
   - НЕ должно быть: `http://localhost:3000/*`

4. **Важно:** Убедитесь, что URL сохранен правильно (без опечатки `lsIntq`)

## Шаг 5: Проверьте настройки Supabase

1. **Settings** → **Authentication** → **URL Configuration**:
   - **Site URL**: `http://localhost:3000`
   - **Redirect URLs**: `http://localhost:3000/auth/callback`

2. **Authentication** → **Providers** → **Google**:
   - Переключатель **ВКЛЮЧЕН**
   - Если используете свой Client ID/Secret - они должны быть заполнены

## Шаг 6: Если все еще не работает

1. **Подождите 10-15 минут** после изменения настроек в Google Cloud Console
2. **Очистите cookies** для localhost (или используйте режим инкогнито)
3. **Перезапустите dev сервер**: `npm run dev`
4. **Попробуйте войти снова**

## Что прислать для отладки

1. ✅ Полные логи из терминала (все строки с 🔵)
2. ✅ Скриншот консоли браузера после нажатия кнопки
3. ✅ Скриншот настроек Google Cloud Console (Authorized redirect URIs)
4. ✅ Что показывает адресная строка после нажатия кнопки

