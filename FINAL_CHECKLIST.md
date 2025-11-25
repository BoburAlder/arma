# ✅ Финальный чеклист для исправления OAuth

## 🔍 Проверка 1: Google Cloud Console

В **Authorized redirect URIs** должно быть **ТОЧНО**:
```
https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
```

**Важно:**
- `lslntq` (с маленькой буквой 'l'), НЕ `lsIntq` (с большой 'I')
- НЕ должно быть локальных URLs типа `http://localhost:3000/*`
- После изменения нажмите **Save**

**⚠️ ВАЖНО:** Изменения в Google Cloud Console могут вступить в силу через 5 минут - несколько часов. Подождите несколько минут после сохранения.

## 🔍 Проверка 2: Supabase Dashboard

1. **Settings** → **Authentication** → **URL Configuration**:
   - **Site URL**: `http://localhost:3000` ✓
   - **Redirect URLs**: 
     - `http://localhost:3000/auth/callback` ✓
     - `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback` ✓

2. **Authentication** → **Providers** → **Google**:
   - Переключатель **ВКЛЮЧЕН** ✓
   - Сохранено ✓

## 🔍 Проверка 3: Логи в терминале

После попытки входа в терминале, где запущен `npm run dev`, должны быть логи:

```
🔵 Callback received:
  Full URL: http://localhost:3000/auth/callback
  Code: ✓ PRESENT или ✗ MISSING
  🍪 All cookies: [...]
  📋 Session check: {...}
```

**Пришлите эти логи!**

## 🔍 Проверка 4: Консоль браузера

После нажатия "Sign in with Google" в консоли браузера (F12 → Console) должно быть:

```
🔵 Starting Google OAuth...
📍 Current origin: http://localhost:3000
📍 Redirect URL: http://localhost:3000/auth/callback
🔵 OAuth config: {...}
📦 OAuth Response: {...}
✅ Redirecting to: https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?...
```

**Если вы видите редирект на Supabase URL - это правильно!**

## 🔍 Проверка 5: Адресная строка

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

## 🛠️ Действия

1. ✅ Убедитесь, что опечатка в Google Cloud Console исправлена (`lsIntq` → `lslntq`)
2. ✅ Сохраните изменения в Google Cloud Console
3. ⏳ **Подождите 5-10 минут** после сохранения (изменения могут вступить в силу не сразу)
4. ✅ Очистите cookies для localhost (или используйте режим инкогнито)
5. ✅ Перезапустите dev сервер: `npm run dev`
6. ✅ Попробуйте войти снова
7. 📋 Пришлите логи из терминала после попытки входа

## 🔧 Если все еще не работает

1. Проверьте, что в Google Cloud Console URL сохранен правильно (без опечатки)
2. Проверьте, что прошло достаточно времени после сохранения (5-10 минут)
3. Попробуйте создать новый OAuth Client ID в Google Cloud Console с правильным URL с самого начала
4. Пришлите логи из терминала - они покажут, что именно происходит

