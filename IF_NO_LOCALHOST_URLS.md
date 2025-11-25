# 🔍 Если локальных URLs нет в Google Cloud Console

## Проверка 1: Правильный ли URL указан?

В Google Cloud Console в **Authorized redirect URIs** должно быть **ТОЧНО**:

```
https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
```

**Проверьте:**
- `lslntq` (с маленькой буквой 'l'), НЕ `lsIntq` (с большой 'I')
- НЕ `lsintq` (без 'l')
- Должен начинаться с `https://`
- Должен заканчиваться на `/auth/v1/callback`

## Проверка 2: Что происходит при нажатии кнопки?

1. Откройте консоль браузера (F12 → Console)
2. Очистите консоль (Ctrl+L)
3. Нажмите "Sign in with Google"
4. **Посмотрите, что выводится в консоли**

**Должны быть логи:**
```
🔵 Starting Google OAuth...
✅ Redirecting to: https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?...
```

**Если вы НЕ видите редирект на Supabase URL** - проблема в настройках Supabase.

**Если вы видите редирект на Supabase URL** - проблема в Google Cloud Console (неправильный URL или изменения еще не вступили в силу).

## Проверка 3: Что показывает адресная строка?

После нажатия "Sign in with Google" следите за адресной строкой:

✅ **Правильный flow:**
1. `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&redirect_to=http://localhost:3000/auth/callback`
2. `https://accounts.google.com/...`
3. `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback?code=...`
4. `http://localhost:3000/auth/callback?code=...`
5. `http://localhost:3000/dashboard` ✅

❌ **Неправильный flow:**
1. `https://accounts.google.com/...`
2. `http://localhost:3000/auth/callback` ← БЕЗ КОДА!

Если видите неправильный flow - проблема в Google Cloud Console (неправильный URL или изменения еще не вступили в силу).

## Проверка 4: Настройки Supabase

1. **Settings** → **Authentication** → **URL Configuration**:
   - **Site URL**: `http://localhost:3000` (без слеша)
   - **Redirect URLs**: 
     - `http://localhost:3000/auth/callback`
     - `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback`

2. **Authentication** → **Providers** → **Google**:
   - Переключатель **ВКЛЮЧЕН**
   - Если используете свой Client ID/Secret - они должны быть заполнены
   - **Сохраните**

## Проверка 5: Изменения вступили в силу?

В Google Cloud Console указано: "It may take 5 minutes to a few hours for settings to take effect".

**Подождите 10-15 минут** после последнего изменения в Google Cloud Console.

## Что сделать сейчас

1. ✅ Проверьте, что в Google Cloud Console URL правильный (без опечатки)
2. ✅ Проверьте консоль браузера - куда перенаправляет после нажатия кнопки
3. ✅ Проверьте адресную строку - какой flow вы видите
4. ✅ Подождите 10-15 минут после последнего изменения
5. ✅ Очистите cookies и перезапустите dev сервер
6. ✅ Попробуйте войти снова

## Если все еще не работает

1. **Создайте новый OAuth Client ID** в Google Cloud Console
2. **С правильным URL с самого начала**: `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback`
3. **Обновите Client ID и Secret в Supabase Dashboard**
4. **Попробуйте войти снова**

## Что прислать для отладки

1. ✅ Скриншот настроек Google Cloud Console (Authorized redirect URIs)
2. ✅ Скриншот консоли браузера после нажатия кнопки
3. ✅ Что показывает адресная строка после нажатия кнопки (куда перенаправляет)

