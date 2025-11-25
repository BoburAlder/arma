# 📧 Настройка Email в Supabase

## Проблема
- При регистрации письмо не приходит на Gmail
- При использовании Magic Link письмо приходит, но ссылка не работает

## Решение

### Вариант 1: Отключить Email Confirmations (для разработки)

1. В Supabase Dashboard: **Authentication** → **Providers** → **Email**
2. Найдите настройку **"Enable email confirmations"**
3. **Отключите** её (переключатель должен быть выключен)
4. **Сохраните**

Теперь регистрация будет работать сразу без подтверждения email.

### Вариант 2: Настроить SMTP (для продакшена)

1. В Supabase Dashboard: **Settings** → **Auth** → **SMTP Settings**
2. Настройте SMTP сервер (Gmail, SendGrid, и т.д.)
3. Или используйте встроенный SMTP от Supabase

### Вариант 3: Проверить настройки Email Provider

1. В Supabase Dashboard: **Authentication** → **Providers** → **Email**
2. Убедитесь, что переключатель **"Enable Email provider"** включен
3. Проверьте настройки:
   - **Enable email confirmations** - для регистрации требуется подтверждение
   - **Secure email change** - безопасная смена email
   - **Double confirm email changes** - двойное подтверждение смены email

## Для Magic Link

Magic Link должен работать сразу, если Email provider включен. Если письма не приходят:

1. Проверьте папку "Спам" в Gmail
2. Проверьте настройки SMTP в Supabase
3. Убедитесь, что Email provider включен

## Проверка

После настройки:
1. Попробуйте зарегистрироваться через Email/Password
2. Если email confirmations отключены - вы сразу войдете в систему
3. Если email confirmations включены - проверьте email (и папку "Спам")
4. Попробуйте Magic Link - письмо должно прийти

