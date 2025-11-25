# Исправление ошибки "no_code" в Google OAuth

## Проблема
После входа через Google появляется ошибка "no_code" - это значит, что Supabase не передаёт код в callback URL.

## Решение

### Шаг 1: Проверьте настройки в Supabase Dashboard

1. **Откройте Supabase Dashboard**
2. **Settings → Authentication → URL Configuration**
3. **Site URL** должен быть: `http://localhost:3000`
4. **Redirect URLs** - добавьте ТОЧНО такой URL:
   ```
   http://localhost:3000/auth/callback
   ```
   ⚠️ ВАЖНО: Без слеша в конце, без лишних символов!

### Шаг 2: Проверьте Google Provider

1. **Authentication → Providers → Google**
2. Убедитесь, что переключатель **ВКЛЮЧЕН**
3. Сохраните изменения

### Шаг 3: Очистите кеш и попробуйте снова

1. Очистите cookies для localhost
2. Перезапустите dev сервер
3. Попробуйте войти снова

### Шаг 4: Проверьте логи

После нажатия "Sign in with Google":
1. Откройте консоль браузера (F12)
2. Посмотрите, что выводится
3. Проверьте терминал, где запущен `npm run dev` - там должны быть логи из callback route

### Альтернативное решение

Если проблема сохраняется, попробуйте использовать полный URL Supabase callback:

В коде login page измените `redirectTo` на:
```typescript
redirectTo: `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback?redirect_to=${encodeURIComponent(window.location.origin + '/auth/callback')}`
```

Но это не рекомендуется - лучше настроить правильно в Supabase Dashboard.

