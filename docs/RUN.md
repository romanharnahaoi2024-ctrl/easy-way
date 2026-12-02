# Easy Way: як запустити й подивитися демо

Є три способи. Найпростіший — перший (лише клієнт, без бази).

## Спосіб 1. Демо-режим клієнта (без сервера, 2 хвилини)

Потрібен Node.js 18 або новіший (`node -v`).

```bash
cd easy-way/frontend
npm install
npm run dev
```

Відкрити http://localhost:5173. Клієнт працює на вбудованих демо-даних, сервер і база не потрібні.

Вхід (пароль для всіх: `easyway2026`, або просто натиснути картку ролі на екрані входу):

| Роль | Email |
|---|---|
| Перевізник | o.boiko@easyway.lviv.ua |
| Споживач | i.melnyk@easyway.lviv.ua |
| Адміністратор | m.hnatyshyn@easyway.lviv.ua |
| Аудитор | a.tkach@easyway.lviv.ua |

Що показати: мапа (під споживачем) → «Обмін даними» → набір gps-demo → 200 і 7 кроків; «Згоди» → відкликати → знову запит → 403 на кроці 4; перевізник → «GPS-файл з помилкою (lat = 95)» → 422; аудитор → журнал із request_id; споживач відкриває /audit → сторінка 403. Кнопка «Скинути демо-дані» в меню повертає початковий стан.

## Спосіб 2. Повний стек із справжнім сервером і PostgreSQL (Docker)

Потрібен Docker Desktop.

```bash
cd easy-way
cp .env.example .env
```

У `.env` заповнити: `POSTGRES_PASSWORD` (будь-який пароль), `JWT_SECRET` (щонайменше 32 символи, наприклад результат `openssl rand -hex 32`), `DEMO_SEED_PASSWORD` (пароль демо-користувачів; якщо залишити порожнім, seed згенерує його і виведе в консоль), `VITE_USE_MOCK=false`.

```bash
docker compose up --build -d          # саме з --build
docker compose exec backend python -m app.seed
curl http://localhost:8000/health     # {"status":"ok","database":"ok"}
```

Міграції backend виконує сам під час старту; вручну паралельно їх не запускати. Відкрити http://localhost:5173 (клієнт) або http://localhost:8000/docs (Swagger API).

Вхід у справжньому режимі: `demo.admin@easyway.lviv.ua`, `demo.auditor@easyway.lviv.ua`, `demo.carrier@easyway.lviv.ua`, `i.melnyk@easyway.lviv.ua`, `demo.no-consent@easyway.lviv.ua`. Пароль: `DEMO_SEED_PASSWORD` із `.env`.

Увага: GPS-позиції в демоданих стають «застарілими» через 30 секунд. Перед показом або скриншотами знову виконати `docker compose exec backend python -m app.seed`.

Після зміни коду завжди `docker compose up --build -d`, інакше працюватиме старий образ. Зупинити: `docker compose down` (дані бази лишаються в томі `db_data`).

## Спосіб 3. Демо в інтернеті (Vercel)

Демо-режим клієнта можна виставити як статичний сайт:

1. На vercel.com: Add New → Project → імпортувати GitHub-репозиторій `easy-way`.
2. Root Directory: `frontend`. Framework: Vite. Build Command і Output Directory візьмуться з `frontend/vercel.json` (`npm run build`, `dist`).
3. Змінні середовища не потрібні (за замовчуванням демо-режим).
4. Deploy. Адреса виду `https://…vercel.app` відкривається без сервера.

Сервер (FastAPI + PostgreSQL) на Vercel не запускається; для нього потрібен Docker (спосіб 2) або окремий хостинг. Тому в інтернет виставляють лише демо-режим клієнта.

## Перевірка тестами

```bash
cd frontend && npm test                          # 41 тест клієнта
cd backend && pip install -r requirements.txt && pytest -q   # 94 тести сервера (база не потрібна)
```

## Поширені проблеми

- `JWT_SECRET` порожній або коротший за 32 символи: контейнер backend не стартує.
- Клієнт у Docker показує демо-дані замість сервера: у `.env` має бути `VITE_USE_MOCK=false`, потім `docker compose up --build -d`.
- Порт 5173 зайнятий: не запускати `npm run dev` паралельно з контейнером frontend (CORS сервера дозволяє лише http://localhost:5173).
- Мапа без підкладки: немає інтернету, схематична підкладка нормальна для демо.
