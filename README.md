# Поиск автозапчастей по артикулу

Введите артикул, например `OC90`. Приложение запросит каталог Nirax и покажет совпадения в таблице с производителем, названием и идентификатором детали.

**React · Vite · Node.js · Express · Axios**

## Как проходит запрос

1. [Форма поиска](frontend/src/App.jsx) отправляет артикул на сервер и показывает состояние загрузки. Для пустого результата и ошибки предусмотрены разные сообщения.
2. [Сервер](backend/src/index.js) проверяет артикул и запрашивает Nirax. Логин и пароль остаются на сервере. Он повторно использует токен, обновляет его и при необходимости заново входит в каталог.
3. Браузер получает список деталей в поле `items`.

## Локальный запуск

Понадобятся Node.js, npm и доступ к API Nirax. В первом терминале подготовьте сервер.

```bash
git clone https://github.com/shinigamiyo/auto-parts-search-app.git
cd auto-parts-search-app/backend
npm ci
cp .env.example .env
```

Впишите свои `NIRAX_LOGIN` и `NIRAX_PASSWORD` в локальный `.env`. Оставьте порт 4000, на него настроен [прокси Vite](frontend/vite.config.js). Запустите сервер командой `npm start`.

Во втором терминале откройте корень репозитория и запустите интерфейс.

```bash
cd frontend
npm ci
npm run dev
```

Откройте [localhost:5173](http://localhost:5173) или адрес, который напечатал Vite.

| Проверка | Что показывает |
| --- | --- |
| [GET /api/health](http://localhost:4000/api/health) | Доступность локального сервера без обращения к каталогу |
| [GET /api/search/OC90](http://localhost:4000/api/search/OC90) | Результат запроса в Nirax с вашими настройками |

Для разработки в `backend` доступен `npm run dev` с перезапуском сервера. В `frontend` работают `npm run lint` и `npm run build`.

[Демо на Google Диске](https://drive.google.com/drive/folders/1FjJNLwgBPcXN6PTpO7QnqLomyZX6esTH?usp=sharing) · [Владимир Большаков](https://bolshakov-ai.vercel.app/)
