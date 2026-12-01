# Vocabulary Flashcards

Карточки и тесты по учебнику «Mastering English through Global Debate» (Unit 2 и Unit 3).

- `index.html` — стартовая страница со ссылками на колоды
- `unit2.html` — Unit 2, 93 карточки (flip-карточки, shuffle, EN→RU/RU→EN)
- `unit3.html` — Unit 3, 115 карточек + режим «Тест» (выбор из 4 вариантов, верно/неверно, письменный ответ)

## Как открыть

Просто открыть любой `.html` файл в браузере — ничего устанавливать не нужно.

## Как выложить на GitHub

### Вариант 1: через сайт (без установки чего-либо)

1. Зайдите на https://github.com → **Sign in** (или создайте аккаунт).
2. Справа вверху **+** → **New repository**.
3. Имя: например `vocab-flashcards` → Public → **Create repository**.
4. На странице репозитория → ссылка **«uploading an existing file»** →
   перетащите все 4 файла из этой папки → **Commit changes**.
5. Чтобы друг открыл карточки по ссылке (а не скачивал файлы):
   **Settings** → слева **Pages** → Source: **Deploy from a branch** →
   Branch: **main**, папка **/ (root)** → **Save**.
6. Через пару минут сайт будет доступен по адресу:
   `https://<ваш-логин>.github.io/vocab-flashcards/` — эту ссылку кидаете другу.

### Вариант 2: через командную строку (если установлен git)

```bash
cd <папка-с-файлами>
git init
git add .
git commit -m "vocabulary flashcards"
git branch -M main
git remote add origin https://github.com/<ваш-логин>/vocab-flashcards.git
git push -u origin main
```

Затем включите Pages как в пункте 5 выше.
