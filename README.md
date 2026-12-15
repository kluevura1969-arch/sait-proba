# Сайт-визитка свадебного фотографа

Одностраничный сайт: весь HTML, CSS и JavaScript лежат внутри одного файла `index.html`
(стили и скрипты встроены как `data:`-URI, внешних зависимостей нет).
Изображения — в папке `images/` (webp, около 83 МБ).

## Разделы сайта

- **Главная** — три колонки с избранными кадрами.
- **Свадебные серии** — 8 папок: Александра и Никита, Свадебный фотоальбом,
  Wedding 2-26, Wedding 3-26, Wedding 4-26, Wedding 5-26, Wedding 6-26, Wedding 1-26.
- **Love story** — альбом «Александра и Никита».
- **Семейные фотосессии** — альбом «Семья в парке».
- **О себе**, **Цены**, **Контакты**.

Номера на обложках папок задаются полем `num` у альбома в данных сайта.

## Публикация на GitHub Pages

Репозиторий уже создан локально (ветка `main`, все изменения закоммичены),
поэтому нужен только удалённый репозиторий и `git push`.

1. Войдите на https://github.com (или зарегистрируйтесь, если аккаунта нет).
2. Создайте **пустой** репозиторий: https://github.com/new — имя, например
   `wedding-site`, тип **Public**, галочки «Add a README» и «Add .gitignore» не нужны.
3. В PowerShell из папки сайта выполните:

```powershell
cd C:\DeepSeek\DeepSeek-sait
git remote add origin https://github.com/<логин>/wedding-site.git
git push -u origin main
```

При первом push Git предложит войти: «Sign in with your browser» откроет браузер
для входа в GitHub, либо введите логин и **Personal Access Token** вместо пароля
(Settings → Developer settings → Personal access tokens → Tokens (classic), право `repo`).

4. В репозитории откройте **Settings → Pages**.
5. В блоке **Build and deployment** выберите **Deploy from a branch**, ветку `main`
   и папку `/ (root)`, нажмите **Save**.
6. Через 1–2 минуты сайт будет доступен по адресу
   `https://<логин>.github.io/wedding-site/`.

Чтобы адрес был коротким (`https://<логин>.github.io/`), назовите репозиторий
`<логин>.github.io`.

## Обновление сайта после правок

```powershell
cd C:\DeepSeek\DeepSeek-sait
git add -A
git commit -m "Что изменилось"
git push
```

GitHub Pages обновится автоматически через минуту-две.

## Автор коммитов

В локальном репозитории указан e-mail `yuri.klyuev@example.com`. Чтобы поставить свой:

```powershell
git config user.email "ваша@почта"
git commit --amend --reset-author --no-edit
```
