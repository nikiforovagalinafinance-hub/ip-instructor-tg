# Brand Assets

Два SVG-исходника, готовые к экспорту в PNG для BotFather.

## Файлы

| Файл | Размер | Где использовать |
|---|---|---|
| `icon-512.svg` | 512×512 | Иконка бота (BotFather `/setuserpic`) |
| `icon-640x360.svg` | 640×360 (16:9) | Превью Mini App (BotFather `/newapp` или `/editapp`) |

## Экспорт в PNG

### macOS (Quick Look + Preview)
```bash
# Открыть в Preview → File → Export → Format PNG
open assets/icon-512.svg
```

### CLI вариант 1 — Inkscape
```bash
brew install inkscape   # установка
inkscape assets/icon-512.svg --export-filename=icon-512.png -w 512 -h 512
inkscape assets/icon-640x360.svg --export-filename=icon-640x360.png -w 640 -h 360
```

### CLI вариант 2 — rsvg-convert
```bash
brew install librsvg
rsvg-convert -w 512 -h 512 assets/icon-512.svg > icon-512.png
rsvg-convert -w 640 -h 360 assets/icon-640x360.svg > icon-640x360.png
```

### Браузер (онлайн)
1. https://cloudconvert.com/svg-to-png
2. Загрузить SVG → выбрать размер → скачать PNG

### Figma / Sketch
Открыть SVG → Export как PNG в нужном размере.

## Дизайн-стиль

Использует токены FINTOOLS:
- Фон: `#0d1117` (topbar)
- FINTOOLS бейдж: `#1a1200` + `#f59e0b` (amber)
- ИП-моно: `#4f46e5` (indigo)
- Бейджи ставок: зелёный для 0% и комбо, синий для 1%, серый для 6%
- Шрифты: IBM Plex Mono + Space Grotesk (нужны на системе при экспорте, либо
  иконка использует ближайшие fallback)

## Кастомизация

Если хотите изменить надпись или цвета — отредактируйте SVG в любом редакторе
(VS Code тоже подойдёт — это XML), сохраните и переэкспортируйте PNG.
