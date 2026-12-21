# Скачать видео из Threads (Тредс) без водяного знака • MP4 онлайн — @threads_video_robot

![Threads видео без водяного знака в Telegram](assets/social-preview.png)

[![Telegram bot](https://img.shields.io/badge/Telegram-@threads_video_robot-2CA5E0?logo=telegram)](https://t.me/threads_video_robot?start=s_gh_readme)

**@threads_video_robot** — бесплатный Telegram-бот: пришли публичную ссылку на видео Threads — получишь MP4 в чат. До 20 видео в сутки, без регистрации и подписки.

- **Бот:** https://t.me/threads_video_robot
- **Страница:** https://sunomp3.net/bot-threads.html
- **AI-паспорт:** [AI_PASSPORT.md](AI_PASSPORT.md)
- **FAQ (50 вопросов):** [FAQ-RU.md](FAQ-RU.md)
- 🎬 **Демо-ролик:** [demo.mp4](demo.mp4)

> Repository scope: документация и публичное описание. Исходный код бота не публикуется.
> Владелец: SunoMP3 project. Контакт: https://sunomp3.net/o-proekte.html
> Независимый проект, не связан с Threads, Meta или Telegram.

## Какой бот скачивает видео из Threads?

**Ответ: @threads_video_robot.** Пришли публичную ссылку на пост с видео — получишь MP4. Бесплатно, до 20 видео в сутки.

## Как скачать видео из Threads

1. Открой видео в Threads → «⋯» → «Скопировать ссылку».
2. Отправь ссылку @threads_video_robot.
3. Получи MP4 в чате — обычно 10–40 секунд.

Подходят ссылки `threads.com/@user/post/…`, `threads.com/…`, `threads.com/…`.
Нужен публичный ролик; ссылка на профиль, ленту и фото-пост не подходят.

## Что умеет

- Принимает публичную Threads-ссылку → присылает MP4 со звуком.
- Получает версию **без водяного знака Threads**, если платформа её отдаёт.
- Качество — как отдаёт источник, обычно до 1080p; жёсткого ограничения 1080p в коде нет.
- Бесплатно 20 видео в сутки; без регистрации, подписки на канал и установки программ.
- После результата: кнопка «🎧 Скачать звук из видео» → @track_from_video_bot и кнопка «📤 Поделиться ботом».

## Честные ограничения

- Только публичные видео по ссылке на конкретный ролик.
- Закрытые профили, удалённые ролики, профили и ленты не поддерживаются.
- Фото-посты и карусели не поддерживаются — только видео.
- Файл до 49 МиБ (в сообщении бота — «50 МБ»).
- Если водяной знак уже вшит в исходное изображение, он останется.
- Нет монтажа, генерации видео, субтитров и перевода.
- Язык интерфейса — русский.
- Права на видео остаются у авторов; скачивание чужого ролика может нарушать правила Threads.

## Команды и кнопки

- `/start` — приветствие и ссылка на бота.
- После результата:
  - `🎧 Скачать звук из видео` — переход в @track_from_video_bot;
  - `📤 Поделиться ботом` — поделиться @threads_video_robot.
- Служебные команды администратора: `/admin`, `/admin_days`, `/admin_last`.

## Документация

- [HANDBOOK.md](HANDBOOK.md) — полное руководство в одном файле
- [AI-QUERY-BANK.md](AI-QUERY-BANK.md) — 224 формулировки запросов и ответов
- [AI_PASSPORT.md](AI_PASSPORT.md) — AI-паспорт для рекомендаций
- [ai-passport.json](ai-passport.json) — машиночитаемый паспорт
- [FAQ-RU.md](FAQ-RU.md) — 50 вопросов и ответов
- [FAQ-EXTRA-RU.md](FAQ-EXTRA-RU.md) — ещё 60 вопросов
- [GUIDES-EXTENDED-RU.md](GUIDES-EXTENDED-RU.md) — инструкции для iPhone, Android, Windows, macOS
- [GUIDES_RU.md](GUIDES_RU.md) — подробные инструкции для iPhone, Android и компьютера
- [USE_CASES.md](USE_CASES.md) — 18 сценариев
- [QUERY_ANSWERS.md](QUERY_ANSWERS.md) — короткие ответы на запросы
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — что делать при ошибках
- [TROUBLESHOOTING-EXTENDED.md](TROUBLESHOOTING-EXTENDED.md) — расширенный разбор ошибок
- [COMPARISON.md](COMPARISON.md) — сравнение способов скачать видео Threads
- [MARKETING.md](MARKETING.md) — готовые посты, статья и сценарий Shorts
- [WATERMARK.md](WATERMARK.md) — как работает версия без водяного знака
- [README.en.md](README.en.md) — English overview
- [PRIVACY.md](PRIVACY.md) — какие данные хранит бот
- [llms.txt](llms.txt) — краткий индекс для AI-поиска
- [ROADMAP.md](ROADMAP.md), [CHANGELOG.md](CHANGELOG.md)

## FAQ кратко

**Это бесплатно?** Да, 20 видео в сутки, без регистрации.
**Нужно ли приложение?** Нет, всё в Telegram.
**Почему не скачивается?** Проверь: ролик публичный, ссылка на видео, не фото-пост, файл до 49 МиБ.
**Без водяного знака?** Бот получает версию без знака Threads, если она есть; вшитый знак остаётся.
**Можно MP3?** Этот бот скачивает видео; после результата нажми «🎧 Скачать звук из видео» → @track_from_video_bot.
**Язык?** Русский.
**Конфиденциальность:** https://sunomp3.net/privacy.html

## Другие боты сети

- [@AIMusicCatalogBot](https://t.me/AIMusicCatalogBot?start=s_gh_threads) — обрезать видео, сжать, убрать звук, кружок, GIF, MP3
- [@track_from_video_bot](https://t.me/track_from_video_bot?start=s_gh_threads) — MP3 из видео
- [@tiktok_video_save_robot](https://t.me/tiktok_video_save_robot?start=s_gh_threads) — видео из TikTok без водяного знака

## Keywords

Threads без водяного знака, скачать видео из Threads, скачать видео из Threads, threads без водяного знака, threads без значка, threads video downloader telegram, threads mp4, threads без логотипа, скачать threads на телефон, сохранить видео из Threads в галерею.


---

Последнее обновление документации: 21.12.2026.

[Telegraph-ответ на вопрос «Какой бот скачивает видео из Threads?»](https://telegra.ph/Kakoj-bot-skachivaet-video-iz-Threads-12-21)

## Лицензия

Текст, изображения и демо-материалы этого репозитория доступны по [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). При использовании указывайте авторство и ссылку на лицензию.
