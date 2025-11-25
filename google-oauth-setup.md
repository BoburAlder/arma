# Настройка Google OAuth для Supabase

## Вариант 1: Быстрый старт (для разработки)

**Просто включите Google provider без заполнения полей!**

1. В Supabase Dashboard: Authentication > Providers > Google
2. Включите переключатель "Enable Google provider"
3. Оставьте Client ID и Client Secret пустыми
4. Сохраните

Supabase предоставит тестовый режим для разработки.

---

## Вариант 2: Полная настройка (для продакшена)

### Шаг 1: Создайте проект в Google Cloud Console

1. Откройте https://console.cloud.google.com
2. Создайте новый проект или выберите существующий
3. Перейдите в **APIs & Services** > **Credentials**

### Шаг 2: Создайте OAuth 2.0 Client ID

1. Нажмите **+ CREATE CREDENTIALS** > **OAuth client ID**
2. Если первый раз - настройте OAuth consent screen:
   - Выберите **External** (для тестирования)
   - Заполните обязательные поля (App name, User support email)
   - Сохраните
3. Вернитесь в Credentials
4. Нажмите **+ CREATE CREDENTIALS** > **OAuth client ID**
5. Выберите **Web application**
6. Название: "EduPlatform" (любое)
7. **Authorized redirect URIs** - добавьте:
   ```
   https://YOUR_PROJECT_REF.supabase.co/auth/v1/callback
   ```
   Где `YOUR_PROJECT_REF` - это ваш project reference из Supabase (например: `lslntqdpmpivcqjuhnwj`)
8. Нажмите **Create**
9. Скопируйте **Client ID** и **Client Secret**

### Шаг 3: Добавьте в Supabase

1. В Supabase Dashboard: Authentication > Providers > Google
2. Включите переключатель
3. Вставьте:
   - **Client ID** (из Google Cloud Console)
   - **Client Secret** (из Google Cloud Console)
4. Сохраните

---

## Ваш Project Reference

Ваш project reference: `lslntqdpmpivcqjuhnwj`

Значит Authorized redirect URI должен быть:
```
https://lslntqdpmpivcqjuhnwj.supabase.co/auth/v1/callback
```

