# 🔍 Проверка настроек Google Cloud Console

## Критически важно!

Проблема "no_code" возникает потому, что **Google перенаправляет напрямую на ваш локальный callback**, минуя Supabase.

## ✅ Правильная настройка

### В Google Cloud Console:

1. Откройте https://console.cloud.google.com
2. Выберите ваш проект
3. **APIs & Services** → **Credentials**
4. Найдите ваш **OAuth 2.0 Client ID**
5. Нажмите на него для редактирования
6. В разделе **Authorized redirect URIs** должно быть **ТОЛЬКО**:

   ```
   https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
   ```

   ❌ **УДАЛИТЕ ВСЕ ЭТИ:**
   - `http://localhost:3000/auth/callback`
   - `http://localhost:3000/*`
   - `http://127.0.0.1:3000/auth/callback`
   - Любые другие локальные URLs

7. **Сохраните изменения**

## 🔄 Правильный flow OAuth

1. Пользователь нажимает "Sign in with Google"
2. Перенаправление на **Supabase**: `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&redirect_to=http://localhost:3000/auth/callback`
3. Supabase перенаправляет на **Google**: `https://accounts.google.com/...`
4. Google перенаправляет обратно на **Supabase**: `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback?code=...`
5. Supabase обрабатывает код и перенаправляет на **ваш callback**: `http://localhost:3000/auth/callback?code=...`
6. Ваш callback обменивает код на сессию и перенаправляет на `/dashboard`

## ❌ Неправильный flow (ваш случай)

1. Пользователь нажимает "Sign in with Google"
2. Перенаправление на Google: `https://accounts.google.com/...`
3. Google перенаправляет **напрямую на ваш callback**: `http://localhost:3000/auth/callback` ← **БЕЗ КОДА!**

Это происходит, если в Google Cloud Console указан локальный URL в Authorized redirect URIs.

## 📋 После исправления

1. **Очистите cookies** для localhost
2. **Перезапустите dev сервер**
3. **Попробуйте войти снова**

## 🔍 Проверка

После нажатия "Sign in with Google" следите за адресной строкой:

✅ **Правильно**: Вы должны увидеть редирект на:
```
https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&...
```

❌ **Неправильно**: Если вы видите прямой редирект на:
```
http://localhost:3000/auth/callback
```
Значит настройки в Google Cloud Console все еще неправильные.

