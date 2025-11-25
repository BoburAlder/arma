# 🔧 Исправление Magic Link

## Проблема
При нажатии на ссылку в Magic Link письме открывается неправильный URL с опечаткой: `IsIntqdpmpivcqjuhnwj.supabase.co` вместо `lslntqdpmpivcqjuhnwj.supabase.co`

## Решение

### Шаг 1: Проверьте настройки Supabase

1. В Supabase Dashboard: **Settings** → **Authentication** → **URL Configuration**
2. Проверьте **Site URL**: должно быть `http://localhost:3000` (без слеша)
3. Проверьте **Redirect URLs**: должно быть:
   ```
   http://localhost:3000/auth/callback
   https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
   ```
4. **Сохраните**, если что-то изменили

### Шаг 2: Отключите Email Confirmations (для разработки)

1. **Authentication** → **Providers** → **Email**
2. Найдите "Enable email confirmations"
3. **Отключите** (переключатель выключен)
4. **Сохраните**

Теперь регистрация будет работать сразу без подтверждения email.

### Шаг 3: Проверьте Magic Link

1. Откройте `http://localhost:3000/login`
2. Введите email
3. Нажмите "Send Magic Link"
4. Проверьте email (и папку "Спам")
5. **Посмотрите на ссылку в письме** - она должна вести на:
   ```
   https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/verify?token=...&type=magiclink&redirect_to=http://localhost:3000/auth/callback
   ```

Если ссылка ведет на неправильный URL (`IsIntq` вместо `lslntq`) - проблема в настройках Supabase.

### Шаг 4: Альтернатива - Email/Password без подтверждения

Если Magic Link не работает, используйте Email/Password:

1. Отключите "Enable email confirmations" в Supabase
2. Зарегистрируйтесь через Email/Password
3. Вы сразу войдете в систему без подтверждения email

## Проверка

После исправления:
1. Попробуйте зарегистрироваться через Email/Password - вы сразу войдете в систему
2. Попробуйте Magic Link - ссылка должна работать правильно

