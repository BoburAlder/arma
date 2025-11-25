# YouTube Processing Progress - Setup Instructions

## Что было сделано

Мы добавили точный прогресс-бар для обработки YouTube видео и отображение транскрипта во время и после обработки.

## Установка

### 1. Обновите базу данных

Откройте **Supabase Dashboard → SQL Editor** и выполните следующий SQL:

```sql
-- Add processing_progress and processing_status columns to materials table
ALTER TABLE materials 
ADD COLUMN IF NOT EXISTS processing_progress INTEGER DEFAULT 0,
ADD COLUMN IF NOT EXISTS processing_status TEXT DEFAULT 'queued';

-- Update existing materials to have completed status if they have full_text
UPDATE materials 
SET processing_progress = 100, processing_status = 'completed' 
WHERE full_text IS NOT NULL;
```

### 2. Перезапустите приложение

```bash
npm run dev
```

## Как это работает

### Во время обработки YouTube видео:

1. **Точный прогресс-бар** (0-100%):
   - 0-10%: Инициализация
   - 10-20%: Получение субтитров YouTube
   - 20-50%: Скачивание аудио и транскрибация через Whisper
   - 50-60%: Обработка текста
   - 60-80%: Генерация summary
   - 80-100%: Генерация notes

2. **Статусы обработки**:
   - "Waiting to start..."
   - "Getting YouTube subtitles..."
   - "Downloading audio for Whisper..."
   - "Transcribing audio with Whisper AI..."
   - "Processing transcription..."
   - "Generating summary..."
   - "Generating study notes..."
   - "Processing complete!"

3. **Отображение видео и транскрипта**:
   - На странице `/dashboard/materials/processing?id=...` показывается:
     - Прогресс-бар с точным процентом
     - YouTube видео (можно смотреть во время обработки)
     - Транскрипт (появляется сразу как только готов)
   
   - На странице материала `/dashboard/materials/[id]`:
     - YouTube видео вверху
     - Полный транскрипт снизу с возможностью выделения текста

## Технические детали

### Новые колонки в БД:
- `processing_progress` (INTEGER): Прогресс обработки 0-100
- `processing_status` (TEXT): Текущий статус обработки

### Обновленные файлы:
1. `/app/actions/processMaterial.ts` - добавлены обновления прогресса
2. `/lib/youtube-transcription.ts` - добавлен callback для прогресса
3. `/app/actions/getProcessingStatus.ts` - использует прогресс из БД
4. `/app/dashboard/materials/processing/page.tsx` - показывает видео и транскрипт
5. `/app/dashboard/materials/[id]/MaterialDocumentView.tsx` - видео + транскрипт

## Преимущества

✅ **Точный прогресс** вместо бесконечной загрузки
✅ **Видео доступно** во время обработки
✅ **Транскрипт появляется** сразу как готов
✅ **Понятные статусы** на русском языке
✅ **Whisper + YouTube субтитры** для максимальной точности
