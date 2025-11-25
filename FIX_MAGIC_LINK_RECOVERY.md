# 🔧 Исправление Magic Link и Recovery Link

## Проблема
При переходе по ссылке из email (Magic Link или Recovery) получается ошибка "no_code".

## Причина
Supabase может перенаправлять на callback URL без параметров `code` или `token`, если:
1. Токен уже был использован (токены можно использовать только один раз)
2. Токен истек
3. Неправильно настроен redirect URL в Supabase

## Решение

### Шаг 1: Проверьте настройки Supabase

1. В Supabase Dashboard: **Settings** → **Authentication** → **URL Configuration**
2. Проверьте **Site URL**: должно быть `http://localhost:3000` (без слеша)
3. Проверьте **Redirect URLs**: должно быть:
   ```
   http://localhost:3000/auth/callback
   ```
4. **Сохраните**, если что-то изменили

### Шаг 2: Проверьте формат ссылок в email

Когда вы получаете Magic Link или Recovery Link, ссылка должна выглядеть так:

**Magic Link:**
```
https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/verify?token=...&type=magiclink&redirect_to=http://localhost:3000/auth/callback
```

**Recovery Link:**
```
https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/verify?token=...&type=recovery&redirect_to=http://localhost:3000/auth/callback
```

**Важно:** 
- URL должен начинаться с `https://lslntqdpmpivcqjuhnwj.supabase.co` (не `IsIntq`)
- `redirect_to` должен быть `http://localhost:3000/auth/callback`

### Шаг 3: Что происходит при переходе по ссылке

1. Пользователь переходит по ссылке из email
2. Supabase проверяет токен на своей стороне
3. Если токен валидный, Supabase устанавливает сессию через cookies
4. Supabase перенаправляет на `redirect_to` URL (наш callback)
5. Наш callback проверяет сессию и перенаправляет на dashboard

**Если токен истек или был использован:**
- Supabase перенаправляет на callback без параметров
- Наш callback проверяет сессию
- Если сессии нет, показываем сообщение об ошибке

### Шаг 4: Попробуйте снова

1. **Запросите новую ссылку** (Magic Link или Recovery)
2. **Перейдите по ссылке сразу** (не ждите долго - токены могут истечь)
3. **Используйте ссылку только один раз** (токены можно использовать только один раз)

### Шаг 5: Проверьте логи

1. Откройте консоль браузера (F12 → Console)
2. Перейдите по ссылке из email
3. Посмотрите, что выводится в консоли

**Должны быть логи:**
```
🔵 Callback received:
  Full URL: http://localhost:3000/auth/callback?...
  Token: ✓ PRESENT
  Type: magiclink (или recovery)
```

**Если вы видите:**
```
❌ No code, no token, and no user session found
```

Значит токен истек или был использован. Запросите новую ссылку.

## Альтернатива: Использовать Email/Password

Если Magic Link и Recovery Link не работают, используйте Email/Password:

1. Откройте `http://localhost:3000/login`
2. Введите email и пароль
3. Нажмите "Sign In"

Если забыли пароль, можно:
1. Удалить пользователя в Supabase Dashboard
2. Зарегистрироваться заново

## Отладка

Если проблема сохраняется:

1. Проверьте логи в терминале (где запущен `npm run dev`)
2. Проверьте логи в консоли браузера
3. Проверьте настройки Supabase (Site URL, Redirect URLs)
4. Убедитесь, что используете правильный email

