# Notice — бот для выдачи и проверки заданий

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram_3-26A5E4?logo=telegram&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

Telegram-бот для небольшой команды: администратор создаёт задания с дедлайном, исполнители берут их и сдают результат файлами, проверяющие принимают работу.

## Роли и команды

| Роль | Команда | Действие |
|------|---------|----------|
| Все | `/start` | начать диалог |
| Исполнитель | `/get_task` | список доступных заданий |
| | `/my_tasks` | мои задания |
| | `/finish_task` | сдать задание: прикрепить файлы и отправить на проверку |
| Администратор | `/create_task` | создать задание: название, описание, срок |
| | `/add_executor` | назначить исполнителя |
| | `/set_checker`, `/remove_checker` | назначить или снять проверяющего |
| Проверяющий | кнопка «Принять» | принять сданное задание |

Задания и их статусы хранятся в JSON (`tasks.json`, `data.json`), диалоги построены на FSM aiogram.

## Структура

```
bot.py           # точка входа
tgbot/
├── handlers/    # user.py и admin.py
├── models/      # Quest, Worker, Checker
├── misc/        # состояния, команды, работа с JSON
├── keyboards/   # reply- и inline-клавиатуры
└── filters/     # фильтр администратора
```

## Запуск

```sh
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

Создайте `.env`:

```env
BOT_TOKEN=<токен от @BotFather>
ADMINS=<id администраторов через запятую>
USE_REDIS=False
```

```sh
python3 bot.py
# или
docker compose up -d --build
```
