# 🔍 Проблема: Редирект на Supabase правильный, но Google возвращает без кода

## Что происходит

✅ **Правильно:**
- Код работает правильно
- Редирект идет на Supabase: `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?...`
- Supabase настроен правильно

❌ **Проблема:**
- Google возвращает без кода
- Callback приходит на `http://localhost:3000/auth/callback` без параметра `code`

## Причина

**Google перенаправляет напрямую на наш callback, минуя Supabase.** Это происходит потому, что в Google Cloud Console в **Authorized redirect URIs** указан неправильный URL или изменения еще не вступили в силу.

## Решение

### Шаг 1: Проверьте Google Cloud Console

1. Откройте https://console.cloud.google.com
2. **APIs & Services** → **Credentials**
3. Найдите ваш **OAuth 2.0 Client ID**
4. В разделе **Authorized redirect URIs** должно быть **ТОЧНО**:

   ```
   https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
   ```

   **Проверьте:**
   - `lslntq` (с маленькой буквой 'l'), НЕ `lsIntq` (с большой 'I')
   - Должен начинаться с `https://`
   - Должен заканчиваться на `/auth/v1/callback`
   - **НЕ должно быть** локальных URLs (`http://localhost:3000/*`)

5. **Сохраните изменения**

### Шаг 2: Подождите

В Google Cloud Console указано: **"It may take 5 minutes to a few hours for settings to take effect"**.

**Подождите 10-15 минут** после сохранения изменений.

### Шаг 3: Очистите и перезапустите

1. **Очистите cookies** для localhost:
   - Chrome: F12 → Application → Cookies → localhost → Delete All
   - Или используйте режим инкогнито (Cmd+Shift+N)

2. **Перезапустите dev сервер**:
   ```bash
   # В терминале нажмите Ctrl+C
   npm run dev
   ```

3. **Попробуйте войти снова**

### Шаг 4: Проверьте flow

После нажатия "Sign in with Google" следите за адресной строкой:

✅ **Правильный flow:**
1. `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&redirect_to=http://localhost:3000/auth/callback`
2. `https://accounts.google.com/...`
3. `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback?code=...` ← **ВАЖНО: должен быть редирект на Supabase с кодом!**
4. `http://localhost:3000/auth/callback?code=...`
5. `http://localhost:3000/dashboard` ✅

❌ **Неправильный flow (ваш случай):**
1. `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&redirect_to=http://localhost:3000/auth/callback`
2. `https://accounts.google.com/...`
3. `http://localhost:3000/auth/callback` ← **БЕЗ КОДА!** (Google перенаправил напрямую)

Если видите неправильный flow - проблема в Google Cloud Console (неправильный URL или изменения еще не вступили в силу).

## Если все еще не работает

1. **Создайте новый OAuth Client ID** в Google Cloud Console
2. **С правильным URL с самого начала**: `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback`
3. **Обновите Client ID и Secret в Supabase Dashboard**
4. **Попробуйте войти снова**

## Что прислать для отладки

1. ✅ Скриншот настроек Google Cloud Console (Authorized redirect URIs)
2. ✅ Что показывает адресная строка после нажатия кнопки (все редиректы)
3. ✅ Полные логи из терминала (все строки с 🔵 и ⚠️)

