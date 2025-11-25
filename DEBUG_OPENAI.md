# Отладка проблемы с OpenAI API ключом

Если вы добавили API ключ, но ошибка остаётся, выполните следующие шаги:

## Шаг 1: Проверка файла .env.local

1. Убедитесь, что файл `.env.local` находится в корне проекта (рядом с `package.json`)
2. Убедитесь, что файл называется именно `.env.local` (с точкой в начале, без расширения)
3. Откройте файл и проверьте формат:

**Правильный формат:**
```
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
OPENAI_API_KEY=sk-proj-ваш-ключ-здесь
```

**Неправильные форматы:**
```
OPENAI_API_KEY="sk-proj-ключ"  ❌ (не используйте кавычки)
OPENAI_API_KEY = sk-proj-ключ  ❌ (не используйте пробелы вокруг =)
OPENAI_API_KEY=sk-proj-ключ   ❌ (лишние пробелы в конце)
```

## Шаг 2: Перезапуск сервера

После изменения `.env.local` **ОБЯЗАТЕЛЬНО** перезапустите сервер:

1. Остановите сервер (нажмите `Ctrl+C` в терминале, где запущен `npm run dev`)
2. Запустите снова:
   ```bash
   npm run dev
   ```

⚠️ **ВАЖНО**: Next.js читает `.env.local` только при запуске. Изменения не применяются без перезапуска!

## Шаг 3: Проверка чтения переменной

Добавьте временную проверку в код, чтобы убедиться, что ключ читается:

1. Откройте файл `app/actions/processMaterial.ts`
2. Найдите строку:
   ```typescript
   const openai = new OpenAI({
     apiKey: process.env.OPENAI_API_KEY,
   });
   ```
3. Временно добавьте перед ней:
   ```typescript
   console.log('OPENAI_API_KEY exists:', !!process.env.OPENAI_API_KEY);
   console.log('OPENAI_API_KEY length:', process.env.OPENAI_API_KEY?.length);
   console.log('OPENAI_API_KEY starts with:', process.env.OPENAI_API_KEY?.substring(0, 7));
   ```
4. Перезапустите сервер
5. Попробуйте обработать PDF
6. Проверьте консоль сервера (терминал, где запущен `npm run dev`)

Если вы видите:
- `OPENAI_API_KEY exists: false` → ключ не читается
- `OPENAI_API_KEY length: undefined` → ключ не читается
- `OPENAI_API_KEY starts with: undefined` → ключ не читается

## Шаг 4: Проверка формата ключа

Убедитесь, что ваш ключ:
- Начинается с `sk-proj-` или `sk-`
- Не содержит пробелов или переносов строк
- Полностью скопирован (обычно 50+ символов)

## Шаг 5: Проверка баланса OpenAI

1. Перейдите на https://platform.openai.com/account/usage
2. Проверьте, есть ли у вас доступные средства
3. Если баланс = $0, пополните его

## Шаг 6: Проверка ключа через curl

Проверьте, работает ли ключ напрямую:

```bash
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer YOUR_API_KEY_HERE"
```

Замените `YOUR_API_KEY_HERE` на ваш реальный ключ.

Если получаете ошибку 401 — ключ неверный.
Если получаете список моделей — ключ работает, проблема в коде.

## Шаг 7: Очистка кэша Next.js

Иногда Next.js кэширует старые значения:

1. Остановите сервер
2. Удалите папку `.next`:
   ```bash
   rm -rf .next
   ```
3. Запустите сервер снова:
   ```bash
   npm run dev
   ```

## Шаг 8: Проверка переменных окружения в runtime

Добавьте проверку прямо в server action:

В файле `app/actions/processMaterial.ts`, в начале функции `processMaterial`:

```typescript
export async function processMaterial(materialId: string) {
  // Добавьте эту проверку
  if (!process.env.OPENAI_API_KEY) {
    throw new Error('OPENAI_API_KEY is not set in environment variables');
  }
  
  if (!process.env.OPENAI_API_KEY.startsWith('sk-')) {
    throw new Error('OPENAI_API_KEY format is incorrect');
  }
  
  // ... остальной код
}
```

Это покажет точную ошибку, если ключ не читается.

## Частые проблемы

### Проблема: Ключ не читается после перезапуска
**Решение**: 
- Убедитесь, что файл называется `.env.local` (не `.env.local.txt`)
- Убедитесь, что файл в корне проекта
- Удалите `.next` и перезапустите

### Проблема: "Incorrect API key provided"
**Решение**:
- Проверьте, что ключ скопирован полностью
- Убедитесь, что нет лишних пробелов
- Проверьте баланс на аккаунте OpenAI

### Проблема: Ключ работает в curl, но не в коде
**Решение**:
- Убедитесь, что перезапустили сервер после изменения `.env.local`
- Проверьте, что используете правильное имя переменной (`OPENAI_API_KEY`, не `OPENAI_KEY`)

## Если ничего не помогает

1. Создайте новый API ключ на https://platform.openai.com/api-keys
2. Удалите старый ключ из `.env.local`
3. Добавьте новый ключ
4. Удалите `.next` папку
5. Перезапустите сервер

