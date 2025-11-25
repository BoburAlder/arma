# 🔧 Решение проблемы "no_code"

## Проблема
Callback приходит без кода. Google перенаправляет напрямую на наш callback, минуя Supabase.

## ✅ Пошаговое решение

### Шаг 1: Проверьте консоль браузера

1. Откройте страницу логина: `http://localhost:3000/login`
2. Откройте консоль браузера (F12 → Console)
3. Очистите консоль (Ctrl+L)
4. Нажмите "Sign in with Google"
5. **Посмотрите, что выводится в консоли**

**Должно быть:**
```
🔵 Starting Google OAuth...
📍 Current origin: http://localhost:3000
📍 Redirect URL: http://localhost:3000/auth/callback
🔵 OAuth config: {...}
📦 OAuth Response: {...}
✅ Redirecting to: https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&...
```

**Если вы НЕ видите редирект на Supabase URL** - проблема в настройках Supabase.

**Если вы видите редирект на Supabase URL** - переходите к Шагу 2.

### Шаг 2: Проверьте адресную строку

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

**Если видите неправильный flow** - проблема в Google Cloud Console. Переходите к Шагу 3.

### Шаг 3: Проверьте Google Cloud Console

1. Откройте https://console.cloud.google.com
2. Выберите ваш проект
3. **APIs & Services** → **Credentials**
4. Найдите ваш **OAuth 2.0 Client ID** (для EduPlatform)
5. Нажмите на него для редактирования
6. В разделе **Authorized redirect URIs** проверьте:

   **Должно быть ТОЛЬКО:**
   ```
   https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
   ```

   **НЕ должно быть:**
   - `http://localhost:3000/auth/callback`
   - `http://localhost:3000/*`
   - `https://lsIntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback` (с опечаткой)
   - Любые другие локальные URLs

7. **Если URL неправильный:**
   - Исправьте на: `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback`
   - Нажмите **Save**
   - **Подождите 10-15 минут** (изменения могут вступить в силу не сразу)

### Шаг 4: Проверьте настройки Supabase

1. **Settings** → **Authentication** → **URL Configuration**:
   - **Site URL**: `http://localhost:3000` (без слеша)
   - **Redirect URLs**: 
     - `http://localhost:3000/auth/callback`
     - `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback`

2. **Authentication** → **Providers** → **Google**:
   - Переключатель **ВКЛЮЧЕН**
   - Если используете свой Client ID/Secret - они должны быть заполнены
   - **Сохраните**

### Шаг 5: Очистите и перезапустите

1. **Очистите cookies** для localhost:
   - Chrome: F12 → Application → Cookies → localhost → Delete All
   - Или используйте режим инкогнито (Cmd+Shift+N)

2. **Перезапустите dev сервер**:
   ```bash
   # В терминале нажмите Ctrl+C
   npm run dev
   ```

3. **Попробуйте войти снова**

### Шаг 6: Если все еще не работает

**Вариант A: Создайте новый OAuth Client ID**

1. В Google Cloud Console создайте **новый** OAuth 2.0 Client ID
2. В **Authorized redirect URIs** сразу добавьте правильный URL:
   ```
   https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
   ```
3. Скопируйте новый **Client ID** и **Client Secret**
4. В Supabase Dashboard обновите **Client ID** и **Client Secret**
5. Сохраните
6. Попробуйте войти снова

**Вариант B: Используйте тестовый режим Supabase**

1. В Supabase Dashboard: **Authentication** → **Providers** → **Google**
2. **Оставьте Client ID и Client Secret ПУСТЫМИ**
3. Включите переключатель
4. Сохраните
5. Попробуйте войти снова

## 📋 Что прислать для отладки

1. ✅ Скриншот консоли браузера после нажатия кнопки (F12 → Console)
2. ✅ Скриншот настроек Google Cloud Console (Authorized redirect URIs)
3. ✅ Что показывает адресная строка после нажатия кнопки (куда перенаправляет)
4. ✅ Полные логи из терминала (все строки с 🔵)

## 🔍 Быстрая проверка

**Вопрос 1:** После нажатия "Sign in with Google" вы видите редирект на `https://lslntqdpmpivcqjuhnwj.supabase.co/...`?
- ✅ Да → Проблема в Google Cloud Console (Шаг 3)
- ❌ Нет → Проблема в Supabase (Шаг 4)

**Вопрос 2:** В Google Cloud Console в Authorized redirect URIs указан правильный URL (`lslntq`, не `lsIntq`)?
- ✅ Да → Подождите 10-15 минут и попробуйте снова
- ❌ Нет → Исправьте и сохраните (Шаг 3)

