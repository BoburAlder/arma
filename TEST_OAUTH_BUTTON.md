# 🧪 Тест кнопки "Sign in with Google"

## Проблема
В консоли браузера нет логов после нажатия кнопки "Sign in with Google".

## ✅ Что сделать

### Шаг 1: Очистите консоль и нажмите кнопку

1. Откройте страницу: `http://localhost:3000/login`
2. Откройте консоль браузера (F12 → Console)
3. **Очистите консоль** (Ctrl+L или кнопка очистки)
4. **Нажмите кнопку "Sign in with Google"**
5. **Посмотрите, что выводится в консоли**

**Должны быть логи:**
```
🔵 Starting Google OAuth...
📍 Current origin: http://localhost:3000
📍 Redirect URL: http://localhost:3000/auth/callback
🔵 OAuth config: {...}
📦 OAuth Response: {...}
✅ Redirecting to: https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?...
```

**Если вы НЕ видите эти логи** - кнопка не работает или есть ошибка в коде.

### Шаг 2: Проверьте адресную строку

После нажатия кнопки следите за адресной строкой:

✅ **Правильный flow:**
1. `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&redirect_to=http://localhost:3000/auth/callback`
2. `https://accounts.google.com/...`
3. `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback?code=...`
4. `http://localhost:3000/auth/callback?code=...`
5. `http://localhost:3000/dashboard` ✅

❌ **Неправильный flow:**
1. `https://accounts.google.com/...`
2. `http://localhost:3000/auth/callback` ← БЕЗ КОДА!

### Шаг 3: Если кнопка не работает

1. Проверьте, что dev сервер запущен: `npm run dev`
2. Проверьте, что нет ошибок в терминале
3. Попробуйте перезагрузить страницу (Ctrl+R или Cmd+R)
4. Попробуйте в режиме инкогнито

## 📋 Что прислать

1. ✅ Скриншот консоли браузера **после нажатия кнопки** (все логи с 🔵)
2. ✅ Что показывает адресная строка **после нажатия кнопки** (куда перенаправляет)
3. ✅ Есть ли ошибки в консоли браузера после нажатия кнопки

## 🔍 Диагностика

**Вопрос 1:** После нажатия кнопки вы видите логи `🔵 Starting Google OAuth...`?
- ✅ Да → Переходите к Шагу 2
- ❌ Нет → Кнопка не работает, проверьте код

**Вопрос 2:** После нажатия кнопки вы видите редирект на `https://lslntqdpmpivcqjuhnwj.supabase.co/...`?
- ✅ Да → Проблема в Google Cloud Console (проверьте URL, подождите 10-15 минут)
- ❌ Нет → Проблема в Supabase или коде

