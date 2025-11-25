# 🔧 Исправление опечатки в Google Cloud Console

## Проблема
В **Authorized redirect URIs** указан неправильный URL из-за опечатки.

## ❌ Неправильно (сейчас):
```
https://lsintqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
```

## ✅ Правильно (должно быть):
```
https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
```

**Разница:** `lsintq` → `lslntq` (добавьте букву `l` после `ls`)

## Шаги для исправления:

1. В Google Cloud Console найдите ваш OAuth 2.0 Client ID
2. В разделе **Authorized redirect URIs** исправьте URL:
   - Замените `lsintq` на `lslntq`
   - Должно быть: `https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback`
3. Нажмите **Save**
4. Очистите cookies для localhost в браузере
5. Перезапустите dev сервер: `npm run dev`
6. Попробуйте войти снова

После исправления OAuth должен работать корректно!

