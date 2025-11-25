# 🔍 Проверка настроек Email в Supabase

## Проблема
Отключили email confirmations, но все равно система просит подтвердить email.

## Что проверить

### 1. Enable Email Confirmations

1. В Supabase Dashboard: **Authentication** → **Providers** → **Email**
2. Найдите настройку **"Enable email confirmations"**
3. **Убедитесь, что переключатель ВЫКЛЮЧЕН** (серый, не зеленый)
4. **Нажмите "Save"** внизу страницы
5. **Подождите несколько секунд** - настройки должны сохраниться

### 2. Проверьте другие настройки

В том же разделе проверьте:
- **Enable Email provider** - должен быть ВКЛЮЧЕН (зеленый)
- **Secure email change** - может быть выключен
- **Secure password change** - может быть выключен

### 3. Проверьте Site URL

1. **Settings** → **Authentication** → **URL Configuration**
2. **Site URL**: должно быть `http://localhost:3000` (без слеша)
3. **Сохраните**, если что-то изменили

### 4. Попробуйте зарегистрироваться снова

1. Откройте `http://localhost:3000/login`
2. Откройте консоль браузера (F12 → Console)
3. Очистите консоль (Ctrl+L)
4. Нажмите "Нет аккаунта? Зарегистрироваться"
5. Введите email и пароль
6. Нажмите "Sign Up"
7. **Посмотрите, что выводится в консоли**

**Должны быть логи:**
```
🔵 Starting signup...
📦 Signup response: { hasUser: true, hasSession: true, ... }
✅ User registered and logged in immediately (email confirmations disabled)
```

**Если вы видите:**
```
⚠️ Email confirmations enabled - user needs to confirm email
```

Значит настройки не сохранились или есть другая проблема.

## Если все еще не работает

1. **Попробуйте использовать другой email** (может быть, этот email уже зарегистрирован)
2. **Проверьте логи в консоли браузера** - там будет видно, что именно происходит
3. **Проверьте логи в терминале** - там тоже могут быть ошибки

## Альтернатива

Если email confirmations не работают, можно:
1. Использовать только **Email/Password для входа** (не регистрации)
2. Создать пользователя вручную в Supabase Dashboard
3. Использовать **Magic Link** для входа

