# 🗑️ Как удалить локальные URLs из Google Cloud Console

## Где удалить

### Шаг 1: Откройте Google Cloud Console

1. Откройте https://console.cloud.google.com
2. Войдите в свой аккаунт Google
3. Выберите ваш проект (тот, который используете для EduPlatform)

### Шаг 2: Найдите OAuth 2.0 Client ID

1. В левом меню найдите **APIs & Services** (или **APIs и сервисы**)
2. Нажмите на **APIs & Services**
3. В подменю выберите **Credentials** (или **Учетные данные**)

### Шаг 3: Откройте ваш OAuth Client ID

1. В списке **OAuth 2.0 Client IDs** найдите ваш Client ID для EduPlatform
2. Нажмите на него (или на иконку карандаша для редактирования)

### Шаг 4: Удалите локальные URLs

1. Прокрутите вниз до раздела **Authorized redirect URIs** (или **Авторизованные URI перенаправления**)
2. Вы увидите список URLs, например:
   ```
   http://localhost:3000/auth/callback
   http://localhost:3000/*
   https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
   ```

3. **Удалите все локальные URLs:**
   - Найдите `http://localhost:3000/auth/callback`
   - Нажмите на иконку корзины (🗑️) рядом с этим URL
   - Или просто удалите текст из поля
   
   - Найдите `http://localhost:3000/*`
   - Нажмите на иконку корзины (🗑️) рядом с этим URL
   - Или просто удалите текст из поля

4. **Оставьте ТОЛЬКО:**
   ```
   https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
   ```

### Шаг 5: Сохраните изменения

1. Нажмите кнопку **Save** (или **Сохранить**) внизу страницы
2. Дождитесь сообщения об успешном сохранении

### Шаг 6: Подождите

1. **Подождите 10-15 минут** после сохранения
2. Изменения могут вступить в силу не сразу

## Визуальная подсказка

В разделе **Authorized redirect URIs** вы увидите что-то вроде:

```
Authorized redirect URIs
┌─────────────────────────────────────────────────────────┐
│ URIs 1 *                                                │
│ [http://localhost:3000/auth/callback] [🗑️]             │
│                                                          │
│ URIs 2 *                                                │
│ [http://localhost:3000/*] [🗑️]                         │
│                                                          │
│ URIs 3 *                                                │
│ [https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/...] │
│                                                          │
│ [+ Add URI]                                             │
└─────────────────────────────────────────────────────────┘
```

**Удалите строки 1 и 2, оставьте только строку 3.**

## После удаления

1. Очистите cookies для localhost в браузере
2. Перезапустите dev сервер: `npm run dev`
3. Попробуйте войти снова

## Проверка

После исправления при нажатии "Sign in with Google" вы должны увидеть редирект на:
```
https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/authorize?provider=google&...
```

А НЕ на:
```
http://localhost:3000/auth/callback
```

