# Munch Moldova - B2B Landing Page

**Статус:** В разработке ✅ Структура готова, разработка завершена

**Версия:** 1.0.0 (Beta)

**Дата создания:** 2026-07-01

**Дата последнего обновления:** 2026-07-01

**Ответственный:** Dev Team

**Repository:** `/Users/alexandrutiora/munch-b2b-landing`

---

## 🎯 Основная информация

**Название:** Munch Moldova B2B Partnership Landing Page

**Слаг:** `/` (главная страница)

**Целевая аудитория:**
- Владельцы розничных магазинов
- Кафе и рестораны
- Фитнес-центры
- HoReCa заведения в Молдове

### Цель
Привлечение новых партнёров для расширения сети распределения Munch комбучи. Демонстрация возможностей, требований и финансовой привлекательности партнёрства.

---

## 📱 Технологический стек

- **Framework:** Next.js 14 (React)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Forms:** React Hook Form + Zod
- **API:** Next.js API Routes
- **Hosting:** Vercel (рекомендуется)

---

## 🏗️ Структура страницы

### 1. Header
**Компонент:** `Header.tsx`

**Функции:**
- Логотип Munch с иконкой
- Sticky позиционирование
- Кнопка "Become a Partner" для быстрого скролла к формам

**Исходный код:** `src/components/Header.tsx`

---

### 2. Hero Section
**Компонент:** `Hero.tsx`

**Назначение:** Привлечь внимание, установить ценность

**Основные элементы:**
- Заголовок: "The Only Living Kombucha in Moldova"
- Подзаголовок об уникальности
- Два CTA: "Start Partnership" и "Learn More"
- Градиентный фон (зелёный)

**Исходный код:** `src/components/Hero.tsx`

---

### 3. Product Highlights
**Компонент:** `ProductHighlights.tsx`

**Назначение:** Убедить в качестве и уникальности

**Три карточки:**
- 🌿 100% Natural - без добавленного сахара после ферментации
- 🏭 Local Production - местное производство
- ✨ Living Kombucha - живые пробиотики

**Исходный код:** `src/components/ProductHighlights.tsx`

---

### 4. Product Lines
**Компонент:** `ProductLines.tsx`

**Назначение:** Представить два варианта продукции

**Две карточки:**
1. **Standard (0.33L | Пластик)**
   - 5 вкусов: Original, Berry, Mango, Ginger, Pomegranate
   - Минимальный заказ: 25 бутылок
   - Для розницы

2. **Premium (750mL | Стекло)**
   - Все вкусы доступны
   - Минимальный заказ: 6 бутылок
   - Для HoReCa и премиум-сегмента

**Исходный код:** `src/components/ProductLines.tsx`

---

### 5. Financial Opportunity
**Компонент:** `FinancialOpportunity.tsx`

**Назначение:** Показать привлекательность возможности

**Три блока с метриками:**
- 13–20% - Глобальный рост рынка комбучи
- 25–30% - Маржи в розницу
- 50–100% - Маржи в HoReCa

**Фон:** Градиент (зелёный)

**Исходный код:** `src/components/FinancialOpportunity.tsx`

---

### 6. Partnership Requirements
**Компонент:** `PartnershipRequirements.tsx`

**Назначение:** Установить ясные ожидания

**Три категории требований:**

**🧊 Storage**
- Температура: 4-6°C
- Чистые, сухие условия
- Вдали от прямого солнца

**📅 Shelf Life**
- 30 дней от доставки
- FIFO система
- Регулярная ротация

**🕒 Operations**
- Пн-Пт, 9:00-17:00
- Отзывчивая коммуникация

**Информационный блок:** Минимальные заказы (повторение из ProductLines)

**Исходный код:** `src/components/PartnershipRequirements.tsx`

---

### 7. Social Proof
**Компонент:** `SocialProof.tsx`

**Назначение:** Убедить через количество и статистику

**Метрики:**
- 126 партнёров
- 8 районов Кишинёва
- 4 типа мест (розница, кафе, ресторан, фитнес)
- Постоянный рост

**Исходный код:** `src/components/SocialProof.tsx`

---

### 8. Conversion Forms (3 точки входа)
**Компонент:** `ConversionForms.tsx`

**Вспомогательные компоненты:**
- `PartnerSignupForm.tsx` - Регистрация партнёра
- `TastingRequestForm.tsx` - Запрос на дегустацию
- `GeneralInquiryForm.tsx` - Общий вопрос

#### 8.1 Partner Signup Form

**Поля:**
- Full Name (обязательно)
- Phone (обязательно)
- Company Name (обязательно)
- Partner Type: Retail / Cafe / Restaurant / Fitness / Other (обязательно)
- Number of Locations (опционально)
- I agree to terms (обязательно)

**API:** `POST /api/submit-partner-signup`

**Исходный код:** `src/components/Forms/PartnerSignupForm.tsx`

---

#### 8.2 Tasting Request Form

**Поля:**
- Full Name (обязательно)
- Phone (обязательно)
- Company Name (обязательно)
- Preferred Flavor (опционально)
- Preferred Date (опционально)
- Preferred Time (опционально)

**API:** `POST /api/submit-tasting-request`

**Исходный код:** `src/components/Forms/TastingRequestForm.tsx`

---

#### 8.3 General Inquiry Form

**Поля:**
- Full Name (обязательно)
- Phone (обязательно)
- Company Name (обязательно)
- Message (обязательно)

**API:** `POST /api/submit-inquiry`

**Исходный код:** `src/components/Forms/GeneralInquiryForm.tsx`

---

### 9. Footer
**Компонент:** `Footer.tsx`

**Содержание:**
- Краткое описание Munch
- Контактная информация (телефон, email, часы)
- Социальные сети (Facebook, Instagram, LinkedIn)
- Copyright

**Исходный код:** `src/components/Footer.tsx`

---

## 🎨 Дизайн и стиль

### Цветовая палитра

| Назначение | Цвет | HEX | RGB |
|-----------|------|-----|-----|
| Primary (основной) | Зелёный | #1B6B3F | rgb(27, 107, 63) |
| Secondary (вторичный) | Беж | #E8D4C8 | rgb(232, 212, 200) |
| Accent (акцент) | Красный | #D4534F | rgb(212, 83, 79) |
| Success (успех) | Зелёный | #10B981 | rgb(16, 185, 129) |
| Gray (нейтральный) | Серый | #6B7280 и оттенки | — |

**Расположение:**
- `tailwind.config.ts` - конфигурация цветов
- `src/styles/globals.css` - CSS переменные

---

### Типография

**Шрифты:**
- **Body:** Inter (400, 500, 600, 700)
- **Heading:** Poppins (600, 700)
- **Mono:** (для кода, если используется)

**Размеры:**
- H1: 36-48px (2.25rem-3rem)
- H2: 30px (1.875rem)
- H3: 24px (1.5rem)
- Body: 16px (1rem)
- Small: 12-14px

**Источник:** Google Fonts (загружается в `_document.tsx`)

---

### Компоненты

**Базовые компоненты:**
- `Button.tsx` - три варианта (primary, secondary, ghost)
- `Card.tsx` - переиспользуемая карточка с тенью

**Вспомогательные утилиты:**
- Tailwind CSS классы (.btn, .btn-primary, .form-input и т.д.)
- Определены в `src/styles/globals.css`

---

## 📱 Отзывчивость

**Breakpoints (Tailwind):**
- sm: 640px
- md: 768px
- lg: 1024px
- xl: 1280px

**Тестирование:**
- ✅ Мобильный (375px)
- ✅ Планшет (768px)
- ✅ Десктоп (1280px)
- ✅ Большие экраны (1920px+)

---

## ♿ Доступность

- Семантический HTML (`<button>`, `<nav>`, `<section>`)
- ARIA labels на формах
- Достаточный контраст (WCAG AA, минимум 4.5:1)
- Клавиатурная навигация
- Focus состояния видимы

---

## 📊 API Endpoints

### POST /api/submit-partner-signup
**Тело запроса:**
```json
{
  "name": "string",
  "phone": "string",
  "company": "string",
  "partnerType": "retail|cafe|restaurant|fitness|other",
  "locations": "number",
  "agreeToTerms": "boolean"
}
```

**Ответ успеха (200):**
```json
{
  "success": true,
  "message": "Partnership inquiry submitted successfully",
  "data": { "name": "...", "company": "..." }
}
```

---

### POST /api/submit-tasting-request
**Тело запроса:**
```json
{
  "name": "string",
  "phone": "string",
  "company": "string",
  "preferredFlavor": "string",
  "date": "string (YYYY-MM-DD)",
  "time": "string (HH:MM)"
}
```

**Ответ успеха (200):**
```json
{
  "success": true,
  "message": "Tasting request submitted successfully",
  "data": { "name": "...", "company": "..." }
}
```

---

### POST /api/submit-inquiry
**Тело запроса:**
```json
{
  "name": "string",
  "phone": "string",
  "company": "string",
  "message": "string"
}
```

**Ответ успеха (200):**
```json
{
  "success": true,
  "message": "Inquiry submitted successfully",
  "data": { "name": "...", "company": "..." }
}
```

---

## 🔧 Интеграции и расширения

### TODO (для будущего)

**Базы данных:**
- [ ] Подключить базу (Firebase, PostgreSQL, MongoDB)
- [ ] Сохранять формы в БД с таймстемпом

**Email:**
- [ ] Отправлять уведомления на email при заполнении форм
- [ ] Автоматический ответ пользователю

**Analytics:**
- [ ] Google Analytics 4
- [ ] Отслеживание conversions
- [ ] Heatmaps (Hotjar)

**CRM:**
- [ ] Интеграция с Pipedrive / HubSpot
- [ ] Автоматическое создание лидов

**Оплата:**
- [ ] Интеграция платежей для первого заказа (опционально)

---

## 📊 Метрики и KPI

**Основные:**
- Количество заполненных форм партнёрства
- Conversion rate (посетители → лиды)
- Средний lead quality score

**Вторичные:**
- Время на странице
- Bounce rate
- Most viewed section
- Form drop-off rate

**Установка:**
1. Google Analytics 4
2. Facebook Pixel
3. Custom event tracking в `submitForm()`

---

## 🚀 Деплой

### Локально
```bash
cd /Users/alexandrutiora/munch-b2b-landing
npm install
npm run dev
# Откроется на http://localhost:3000
```

### Production (Vercel)
```bash
npm install -g vercel
vercel
# Следуй инструкциям
```

### Docker
```bash
docker build -t munch-landing .
docker run -p 3000:3000 munch-landing
```

---

## 📋 Чек-лист перед запуском

### Функциональность
- [ ] Все формы валидируют данные
- [ ] API endpoints возвращают правильные ответы
- [ ] Успешные сообщения показываются после отправки
- [ ] Нет консольных ошибок

### Дизайн
- [ ] Мобильный вид выглядит хорошо (375px)
- [ ] Планшет нормально (768px)
- [ ] Десктоп полностью функционален (1280px+)
- [ ] Цвета соответствуют бренду

### Производительность
- [ ] Lighthouse score > 80
- [ ] Изображения оптимизированы
- [ ] Нет неиспользуемого CSS
- [ ] Время загрузки < 3 сек на 4G

### SEO и мета
- [ ] Meta title установлен
- [ ] Meta description заполнен
- [ ] Open Graph теги для соцсетей
- [ ] Canonical tag (если нужен)

### Безопасность
- [ ] HTTPS включен на production
- [ ] Нет hardcoded secrets
- [ ] CORS настроен корректно
- [ ] Input validation на фронтенде и бэкенде

---

## 📁 Файлы проекта

```
munch-b2b-landing/
├── src/
│   ├── components/
│   │   ├── Forms/
│   │   │   ├── PartnerSignupForm.tsx
│   │   │   ├── TastingRequestForm.tsx
│   │   │   ├── GeneralInquiryForm.tsx
│   │   │   └── index.ts
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── Header.tsx
│   │   ├── Hero.tsx
│   │   ├── ProductHighlights.tsx
│   │   ├── ProductLines.tsx
│   │   ├── FinancialOpportunity.tsx
│   │   ├── PartnershipRequirements.tsx
│   │   ├── SocialProof.tsx
│   │   ├── ConversionForms.tsx
│   │   └── Footer.tsx
│   ├── pages/
│   │   ├── api/
│   │   │   ├── submit-partner-signup.ts
│   │   │   ├── submit-tasting-request.ts
│   │   │   └── submit-inquiry.ts
│   │   ├── _app.tsx
│   │   ├── _document.tsx
│   │   └── index.tsx
│   ├── styles/
│   │   └── globals.css
│   ├── types/
│   │   └── forms.ts
│   └── utils/
│       └── api.ts
├── public/
│   ├── images/
│   └── fonts/
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── postcss.config.js
├── next.config.js
├── .eslintrc.json
├── .gitignore
├── README.md
└── [конфиги]
```

---

## 🔗 Смежные документы

- **[Brief](../briefs.md)** — оригинальные требования
- **[Checklist](./checklist.md)** — полный чек-лист разработки
- **[Design System](../design-system/)** — цвета и типография
- **[Conventions](../development/conventions.md)** — стиль кода

---

**Последнее обновление:** 2026-07-01

**Версия документации:** 1.0.0
