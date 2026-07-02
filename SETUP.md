# Munch Landing - Setup Instructions

## Prerequisites

Убедись, что у тебя установлены:
- **Node.js** 18 или выше ([скачать](https://nodejs.org/))
- **npm** или **yarn** (обычно идёт с Node.js)
- **Git** (опционально, для версионирования)

Проверь версии:
```bash
node --version  # должно быть v18+
npm --version   # должно быть 8+
```

---

## Quick Start

### 1️⃣ Установи зависимости

```bash
cd /Users/alexandrutiora/munch-b2b-landing
npm install
```

**Это может занять 2-3 минуты.**

### 2️⃣ Запусти dev сервер

```bash
npm run dev
```

**Вывод будет примерно таким:**
```
> munch-b2b-landing@1.0.0 dev
> next dev

  ▲ Next.js 14.2.0
  - Local:        http://localhost:3000
  - Environments: .env.local

✓ Ready in 1.2s
```

### 3️⃣ Открой в браузере

- Перейди на **http://localhost:3000**
- Должен открыться лэндинг
- Форм должны работать (данные логируются в консоль терминала)

### 4️⃣ Для остановки сервера

```bash
Ctrl + C
```

---

## 📝 Основные команды

```bash
# Запуск в режиме разработки (с hot reload)
npm run dev

# Сборка для продакшена
npm run build

# Запуск продакшена локально
npm run start

# Проверка типов TypeScript
npm run type-check

# Запуск linter (ESLint)
npm run lint

# Форматирование кода (если настроен prettier)
# npm run format
```

---

## 📂 Структура папок (краткая)

```
munch-b2b-landing/
├── src/
│   ├── components/      # React компоненты (секции, кнопки, формы)
│   ├── pages/          # Страницы Next.js + API роуты
│   ├── styles/         # Глобальные CSS стили
│   ├── types/          # TypeScript типы для форм
│   └── utils/          # Вспомогательные функции (API клиент)
├── public/             # Статические файлы (изображения и т.д.)
├── package.json        # Зависимости и скрипты
├── tailwind.config.ts  # Конфигурация Tailwind CSS
├── tsconfig.json       # Конфигурация TypeScript
└── README.md           # Подробная документация
```

---

## 🎨 Кастомизация

### Изменить цвета

Отредактируй `tailwind.config.ts`:

```typescript
colors: {
  primary: '#1B6B3F',    // Основной зелёный
  secondary: '#E8D4C8',  // Вторичный беж
  accent: '#D4534F',     // Красный акцент
}
```

Потом перезагрузи браузер.

### Изменить текст

Отредактируй компоненты в `src/components/`. Например, заголовок в Hero:

```typescript
// src/components/Hero.tsx
<h2>Твой новый заголовок здесь</h2>
```

Браузер обновится автоматически.

### Изменить структуру

Все секции это отдельные компоненты в `src/components/`. Ты можешь:
- Удалить секцию из `src/pages/index.tsx`
- Переупорядочить секции
- Добавить новые секции

---

## 🔧 Полезные ссылки

- **[Next.js Документация](https://nextjs.org/docs)** — официальный гайд
- **[Tailwind CSS](https://tailwindcss.com/docs)** — утилиты CSS
- **[React Hook Form](https://react-hook-form.com/)** — работа с формами
- **[TypeScript Handbook](https://www.typescriptlang.org/docs/)** — типизация

---

## 🐛 Решение проблем

### "npm command not found"

Node.js не установлен или не в PATH. Скачай и установи [Node.js](https://nodejs.org/).

### "Port 3000 is already in use"

Другой процесс использует порт 3000. Варианты:
- Закрой другое приложение
- Используй другой порт:
  ```bash
  npm run dev -- -p 3001
  ```

### Формы не работают

Проверь консоль браузера (F12 → Console). Там должны быть логи при отправке форм.

API эндпоинты логируют в терминал (где запущен `npm run dev`).

### TypeScript ошибки

Выполни:
```bash
npm run type-check
```

Это покажет все типовые ошибки.

---

## 📦 Деплой

### На Vercel (рекомендуется для Next.js)

1. Создай аккаунт на [vercel.com](https://vercel.com)
2. Установи Vercel CLI:
   ```bash
   npm install -g vercel
   ```
3. Запусти deploy:
   ```bash
   vercel
   ```
4. Следуй инструкциям

### На другие хостинги

Next.js можно задеплоить практически везде, где есть Node.js:
- Heroku
- Railway
- Render
- AWS, Google Cloud, Azure

Смотри [Next.js Deployment](https://nextjs.org/docs/deployment) для подробностей.

---

## 📚 Дополнительные ресурсы

- **[Документация лэндинга](../../Wiki/wiki/landing-pages/munch.md)** — полная информация о секциях
- **[Brief](../../Wiki/wiki/briefs.md)** — требования от клиента
- **[Design System](../../Wiki/wiki/design-system/)** — цвета, типография
- **[CLAUDE.md](../../CLAUDE.md)** — принципы разработки

---

## ✅ Готово!

Теперь ты готов разрабатывать. Начни с:
1. Запуска сервера (`npm run dev`)
2. Открытия браузера (http://localhost:3000)
3. Редактирования файлов в `src/`

Браузер автоматически перезагружается при сохранении файла. 🎉

**Happy coding!** 🚀
