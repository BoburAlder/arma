# Решение проблемы с Google OAuth

## Проблема: Кнопка "Sign in with Google" ничего не делает

### Шаг 1: Проверьте настройки в Supabase Dashboard

1. **Authentication → URL Configuration:**
   - **Site URL**: `http://localhost:3000`
   - **Redirect URLs**: добавьте оба:
     ```
     http://localhost:3000/auth/callback
     https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
     ```

2. **Authentication → Providers → Google:**
   - ✅ Переключатель "Enable Google provider" должен быть **ВКЛЮЧЕН**
   - Client ID и Client Secret можно оставить пустыми (для тестирования)

### Шаг 2: Проверьте консоль браузера

1. Откройте страницу логина: `http://localhost:3000/login`
2. Нажмите F12 (или Cmd+Option+I на Mac)
3. Перейдите на вкладку **Console**
4. Нажмите кнопку "Sign in with Google"
5. Посмотрите, что выводится в консоли

### Шаг 3: Проверьте Network вкладку

1. В DevTools перейдите на вкладку **Network**
2. Нажмите "Sign in with Google"
3. Посмотрите, есть ли запросы к Supabase
4. Если есть ошибки (красные) - скопируйте их

### Шаг 4: Альтернативный способ - прямой URL

Попробуйте открыть в браузере напрямую:
```
https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&redirect_to=http://localhost:3000/auth/callback
```

### Шаг 5: Проверьте .env.local

Убедитесь, что файл `.env.local` содержит:
```
NEXT_PUBLIC_SUPABASE_URL=https://lslntqdpmpivcqjuhnwj.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=ваш_ключ
```

### Шаг 6: Перезапустите сервер

```bash
# Остановите сервер (Ctrl+C)
npm run dev
```

## Если ничего не помогает

Попробуйте использовать Email/Password вместо Google OAuth для тестирования.

