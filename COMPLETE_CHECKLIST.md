# ✅ Полный чеклист проверки OAuth

## Шаг 1: Проверка кода ✅

Код выглядит правильно:
- ✅ `app/login/page.tsx` - правильно вызывает `signInWithOAuth`
- ✅ `app/auth/callback/route.ts` - правильно обрабатывает callback
- ✅ `lib/supabaseClient.ts` - правильно инициализирован
- ✅ `.env.local` - переменные окружения установлены

## Шаг 2: Проверка Supabase Dashboard

### 2.1 URL Configuration

1. Откройте Supabase Dashboard
2. **Settings** → **Authentication** → **URL Configuration**
3. Проверьте:
   - **Site URL**: `http://localhost:3000` (без слеша)
   - **Redirect URLs**: должны быть оба:
     ```
     http://localhost:3000/auth/callback
     https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
     ```
4. **Сохраните**, если что-то изменили

### 2.2 Google Provider

1. **Authentication** → **Providers** → **Google**
2. Проверьте:
   - Переключатель **ВКЛЮЧЕН** ✅
   - Если используете свой Client ID/Secret - они должны быть заполнены
3. **Сохраните**, если что-то изменили

## Шаг 3: Проверка Google Cloud Console

### 3.1 Authorized redirect URIs

1. Откройте https://console.cloud.google.com
2. Выберите ваш проект
3. **APIs & Services** → **Credentials**
4. Найдите ваш **OAuth 2.0 Client ID** (для EduPlatform)
5. Нажмите на него для редактирования
6. В разделе **Authorized redirect URIs** проверьте:

   **✅ Должно быть ТОЛЬКО:**
   ```
   https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
   ```

   **❌ НЕ должно быть:**
   - `http://localhost:3000/auth/callback`
   - `http://localhost:3000/*`
   - `https://lsIntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback` (с опечаткой)
   - Любые другие локальные URLs

7. **Сохраните изменения**
8. **Подождите 10-15 минут** (изменения могут вступить в силу не сразу)

### 3.2 Проверка Client ID и Secret

1. Убедитесь, что Client ID и Secret скопированы правильно
2. Проверьте, что они добавлены в Supabase Dashboard (если используете свой)

## Шаг 4: Тестирование

1. **Очистите cookies** для localhost:
   - Chrome: F12 → Application → Cookies → localhost → Delete All
   - Или используйте режим инкогнито (Cmd+Shift+N)

2. **Перезапустите dev сервер**:
   ```bash
   # В терминале нажмите Ctrl+C
   npm run dev
   ```

3. **Откройте страницу**: `http://localhost:3000/login`

4. **Откройте консоль браузера** (F12 → Console)

5. **Очистите консоль** (Ctrl+L)

6. **Нажмите "Sign in with Google"**

7. **Следите за адресной строкой** - должен быть flow:
   ```
   1. https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&...
   2. https://accounts.google.com/...
   3. https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback?code=... ← ВАЖНО!
   4. http://localhost:3000/auth/callback?code=...
   5. http://localhost:3000/dashboard ✅
   ```

## Шаг 5: Если все еще не работает

### Вариант A: Использовать тестовый режим Supabase

1. В Supabase Dashboard: **Authentication** → **Providers** → **Google**
2. **Оставьте Client ID и Client Secret ПУСТЫМИ**
3. Включите переключатель
4. **Сохраните**
5. Попробуйте войти снова

Supabase предоставит тестовый режим для разработки.

### Вариант B: Создать новый OAuth Client ID

1. В Google Cloud Console создайте **новый** OAuth 2.0 Client ID
2. В **Authorized redirect URIs** сразу добавьте правильный URL:
   ```
   https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
   ```
3. Скопируйте новый **Client ID** и **Client Secret**
4. В Supabase Dashboard обновите **Client ID** и **Client Secret**
5. **Сохраните**
6. Попробуйте войти снова

## 📋 Что проверить

- [ ] Supabase: Site URL = `http://localhost:3000`
- [ ] Supabase: Redirect URLs содержат оба URL
- [ ] Supabase: Google provider включен
- [ ] Google Cloud Console: Authorized redirect URIs содержит ТОЛЬКО Supabase URL
- [ ] Google Cloud Console: НЕТ локальных URLs
- [ ] Google Cloud Console: URL правильный (без опечатки)
- [ ] Прошло 10-15 минут после последнего изменения
- [ ] Cookies очищены
- [ ] Dev сервер перезапущен
- [ ] После нажатия кнопки видите редирект на Supabase с кодом

