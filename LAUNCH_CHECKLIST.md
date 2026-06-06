# 🚀 Launch Checklist — от файла к работающему Telegram Mini App

Пошаговый чек-лист запуска. Целевое время: **20–30 минут** при использовании GitHub Pages.

---

## ✅ Шаг 1. Подготовить файл

**Проверьте, что у вас есть:**
- [ ] `index.html` (Mini App)
- [ ] `README.md`
- [ ] `USER_GUIDE.md`
- [ ] Этот файл (`LAUNCH_CHECKLIST.md`)

**Откройте `index.html` в браузере локально:**
```bash
# Из директории ip_instructor_tg/:
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Проверьте быстро:
- [ ] Квиз работает (выберите СПб → 4 вопроса «да» → результат 0%)
- [ ] Калькулятор показывает числа при вводе дохода
- [ ] Переключение на «📋 Открытие ИП» работает
- [ ] Тултипы открываются по тапу (например, на «ОКВЭД»)
- [ ] Ссылка «CFO+AI» в шапке открывается

Если что-то не работает — НЕ деплойте, исправьте сначала.

---

## ✅ Шаг 2. Захостить файл (HTTPS обязательно!)

Telegram требует HTTPS. Выберите один из вариантов:

### Вариант A: GitHub Pages (рекомендуется, бесплатно)

1. Создайте репозиторий на GitHub:
```bash
cd /Users/galinan/Git/ip_instructor_tg
git init
git add .
git commit -m "Initial: IP-instructor Telegram Mini App v1"
gh repo create ip-instructor-tg --public --source=. --remote=origin --push
# Если нет gh: создайте репо вручную на github.com, потом git remote add + push
```

2. В GitHub → **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Save

3. Через 1–2 минуты ваш URL: `https://USER.github.io/ip-instructor-tg/`

4. Проверьте, что URL открывается в браузере → должно показать приложение

### Вариант B: Cloudflare Pages (быстрее, без GitHub Actions)

1. https://pages.cloudflare.com → **Create a project** → Connect to Git
2. Выберите репозиторий, framework preset: **None**, Build command: пустое, Output directory: **/**
3. Получите URL `https://your-app.pages.dev`

### Вариант C: Netlify / Vercel
Аналогично Cloudflare Pages, drag-and-drop тоже работает.

**Что бы ни выбрали, скопируйте итоговый HTTPS URL — он понадобится в шагах 4–5.**

---

## ✅ Шаг 3. Создать бота через @BotFather

В Telegram откройте [@BotFather](https://t.me/botfather):

```
/newbot
```

Ответьте на вопросы:
- **Bot name** (видимое имя): `ИП-инструктор`
- **Bot username** (заканчивается на `_bot`): `ip_instructor_dev_bot` (или свой уникальный)

BotFather пришлёт **`BOT_TOKEN`** вида `1234567890:AAH...`. Сохраните его (понадобится только если потом захотите делать бот-команды; для Mini App не обязательно).

---

## ✅ Шаг 4. Создать Mini App в @BotFather

```
/newapp
```

Выберите вашего бота и заполните:

| Поле | Значение |
|---|---|
| **App title** | `ИП-инструктор` |
| **App short description** | `Калькулятор УСН и инструкция по открытию ИП — за 7 шагов` |
| **App description** | См. ниже ⬇ |
| **App photo** | Загрузите файл `icon-640x360.png` (см. шаг 6) |
| **App demo gif** | пропустить (отправьте `/empty`) |
| **App Web URL** | `https://USER.github.io/ip-instructor-tg/` (ваш URL из шага 2) |
| **App short name** | `ip_instructor` |

**App description (вставьте этот текст):**
```
Калькулятор УСН и пошаговая инструкция по открытию ИП для российских разработчиков.

🎯 За 4 вопроса узнаете свою ставку: 0%, 0%→1%, 1% или 6%
🧮 Калькулятор покажет налог, взносы и сумму на руки
📋 7 шагов открытия ИП с объяснениями всех терминов
💡 Учитывает льготы 25+ регионов на 2026 год

Бесплатно, без регистрации.
```

---

## ✅ Шаг 5. Добавить кнопку «Открыть» в бота

```
/setmenubutton
```

Выберите бота, затем:
- **Button text**: `Открыть калькулятор`
- **Web App URL**: `https://USER.github.io/ip-instructor-tg/`

Теперь в чате с ботом снизу появится синяя кнопка **«Открыть калькулятор»**.

---

## ✅ Шаг 6. Брендинг — иконка и превью

См. файл `BRAND_ASSETS.md` в корне репозитория (если есть) или используйте SVG в `assets/`:
- `icon-512.svg` — иконка бота (загружается в `/setuserpic` через BotFather)
- `icon-640x360.svg` — превью Mini App (загружается в `/newapp` или `/editapp`)

Экспортировать SVG в PNG нужного размера:
```bash
# Если есть Inkscape:
inkscape assets/icon-512.svg --export-filename=icon-512.png -w 512 -h 512
inkscape assets/icon-640x360.svg --export-filename=icon-640x360.png -w 640 -h 360

# Или через rsvg-convert:
rsvg-convert -w 512 -h 512 assets/icon-512.svg > icon-512.png
rsvg-convert -w 640 -h 360 assets/icon-640x360.svg > icon-640x360.png
```

Или просто откройте SVG в Figma / Sketch / Photoshop и экспортируйте.

---

## ✅ Шаг 7. Тестирование

В Telegram откройте бота → **«Открыть калькулятор»**:

| Что проверить | Как |
|---|---|
| Тема следует за TG | Включите тёмную тему в TG → должна примениться к приложению |
| BackButton работает | Пройдите 2 шага квиза → нажмите BackButton TG → должно вернуть назад |
| HapticFeedback | Тапайте по Y/N кнопкам → должна быть лёгкая вибрация |
| Поиск регионов | Введите «амур» → должна быть одна запись с badge `0%→1%` |
| Combo логика | Амур + все «да» → результат «0% → потом 1%» |
| Калькулятор | Введите 200000 → числа должны меняться |
| Ссылка «CFO+AI» в шапке | Тап → должен открыть канал внутри Telegram (не в браузере) |
| 7 шагов инструктора | Все 7 экранов, прогресс-бар работает |
| Финал | «Готово!» → баннер + карточка канала появляются с плавным скроллом |

---

## ✅ Шаг 8. Опубликовать ссылку

После проверки **публичная ссылка** на ваш Mini App:

```
https://t.me/ip_instructor_dev_bot/ip_instructor
```

Формат: `t.me/<bot_username>/<app_short_name>`

Пользователи могут:
- Перейти по ссылке → откроется Mini App
- Открыть бота → нажать «Открыть калькулятор»
- Поделиться ссылкой в чатах

---

## 🔧 Обновление после публикации

GitHub Pages / Cloudflare Pages автоматически передеплоят при push:

```bash
git add index.html
git commit -m "Update: fix typo / new region / etc"
git push
# Через 1–2 минуты изменения видны пользователям
```

Никаких действий в BotFather делать не нужно — URL остался прежним.

---

## 📊 Аналитика (опционально, v2)

Текущая версия **без аналитики** (приватность пользователя). Если захотите добавить:
- Telegram Mini Apps Analytics — официальный SDK от Telegram
- Plausible / Umami — light-weight self-hosted
- НЕ добавляйте Google Analytics в TG Mini App (плохо влияет на UX и приватность)

---

## ❓ Troubleshooting

**«Mini App не открывается, пишет error»**
→ Проверьте, что URL начинается с `https://` (не `http`)
→ Откройте URL в обычном браузере на телефоне — должно работать

**«Тёмная тема не применяется»**
→ Перезапустите Telegram (полностью)
→ Очистите кэш Mini App: в BotFather `/deletewebapp` → `/newapp`

**«Регионы не показываются в списке»**
→ Откройте DevTools (на десктопе TG) → Console → проверьте ошибки

**«Не могу опубликовать обновления»**
→ Проверьте, что push в GitHub прошёл: `git status` и `git log -1`
→ В Settings → Pages → проверьте, что Pages Build не упал

---

## 📞 Контакты

Авторский канал: **[@cfoaipractice](https://t.me/cfoaipractice)** — CFO + AI · Честно о внедрении

---

*Готово к запуску · 06.06.2026*
