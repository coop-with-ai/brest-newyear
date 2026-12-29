# Брест · Живая новогодняя площадь (Веб-версия для GitHub Pages)

Готовая однопоточная сборка Godot 4.7.2 (WebGL 2 / Compatibility), которая работает на **GitHub Pages** без дополнительных заголовков `COOP/COEP`.

## Состав папки `web/` (~59 МБ)
- `index.html` — стартовая страница с русским экраном загрузки
- `index.js`, `index.wasm` (37,7 МБ), `index.audio*.worklet.js` — движок Godot 4.7.2 (single-thread)
- `index.pck` (21,2 МБ) — вся 3D-сцена, шейдеры, текстуры и 6 сжатых музыкальных треков (`80 кбит/с`)
- `.nojekyll` — отключает обработку Jekyll на GitHub Pages

## Как опубликовать на GitHub Pages (3 минуты)

### Вариант 1 — отдельный репозиторий для сайта (самый простой)
1. Создайте новый **публичный** репозиторий на GitHub (например, `brest-newyear`).
2. Загрузите **содержимое папки `E:\Projects\brest\web\`** в корень ветки `main`:
   ```powershell
   cd E:\Projects\brest\web
   git init -b main
   git add .
   git commit -m "Publish Brest 3D New Year Square"
   git remote add origin https://github.com/<ВАШ_ЛОГИН>/brest-newyear.git
   git push -u origin main
   ```
3. Откройте на GitHub **Settings → Pages → Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)` → нажмите **Save**.
4. Через 1–2 минуты прогулка откроется по адресу `https://<ВАШ_ЛОГИН>.github.io/brest-newyear/`.

### Вариант 2 — из текущего репозитория (папка `docs/`)
1. Скопируйте содержимое `web/` в папку `docs/` в корне репозитория и запушьте на GitHub.
2. В **Settings → Pages** выберите **Branch:** `main` и папку **`/docs`**.

## Локальный предпросмотр на компьютере
Открывать `index.html` двойным кликом (`file://`) браузеры не разрешают из-за загрузки `.wasm`/`.pck`. Для локальной проверки запустите:
```powershell
C:\Users\resea\anaconda3\python.exe -m http.server 8765 --bind 127.0.0.1 --directory "E:\Projects\brest\web"
```
И откройте `http://127.0.0.1:8765/`.

## Пересборка веб-версии после правок в сцене
```powershell
powershell -ExecutionPolicy Bypass -File E:\Projects\brest\tools\build_web.ps1
```
Windows-сборка (`builds/Brest.exe`) при этом не затрагивается.
