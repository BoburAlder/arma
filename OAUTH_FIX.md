# 🔧 Исправление OAuth "no_code" ошибки

## Проблема
Callback приходит без кода, потому что Google перенаправляет напрямую на наш callback, минуя Supabase.

## ✅ Решение

### Критически важно: настройки в Google Cloud Console

1. Откройте [Google Cloud Console](https://console.cloud.google.com)
2. Выберите ваш проект
3. Перейдите в **APIs & Services** > **Credentials**
4. Найдите ваш **OAuth 2.0 Client ID** (который вы используете для Supabase)
5. Нажмите на него для редактирования
6. В разделе **Authorized redirect URIs** должно быть:

   ```
   https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
   ```

   ❌ **НЕ должно быть:**
   - `http://localhost:3000/auth/callback`
   - `http://localhost:3000/*`
   - Любые другие локальные URLs

7. **Сохраните изменения**

### Проверка настроек в Supabase

1. В Supabase Dashboard: **Settings** → **Authentication** → **URL Configuration**
   - **Site URL**: `http://localhost:3000` (без слеша)
   - **Redirect URLs**: добавьте:
     ```
     http://localhost:3000/auth/callback
     ```

2. **Authentication** → **Providers** → **Google**
   - Переключатель должен быть **включен**
   - Client ID и Client Secret должны быть заполнены (если используете свой)

### Правильный flow OAuth

1. Пользователь нажимает "Sign in with Google"
2. Перенаправление на Supabase: `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&redirect_to=http://localhost:3000/auth/callback`
3. Supabase перенаправляет на Google
4. Google перенаправляет обратно на **Supabase callback**: `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback?code=...`
5. Supabase обрабатывает код, устанавливает сессию
6. Supabase перенаправляет на наш callback: `http://localhost:3000/auth/callback?code=...`
7. Наш callback обменивает код на сессию и перенаправляет на `/dashboard`

### После исправления

1. Очистите cookies для localhost в браузере
2. Перезапустите dev сервер:
   ```bash
   npm run dev
   ```
3. Попробуйте войти снова

### Проверка в браузере

После нажатия "Sign in with Google", посмотрите в адресной строке браузера:

✅ **Правильно**: Вы должны увидеть редирект на:
```
https://accounts.google.com/...
```
А затем на:
```
https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback?code=...
```

❌ **Неправильно**: Если вы видите прямой редирект на:
```
http://localhost:3000/auth/callback
```
Значит в Google Cloud Console указан неправильный Authorized redirect URI.

