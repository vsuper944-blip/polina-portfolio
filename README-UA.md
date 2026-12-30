# Victoria — портфоліо

Простий статичний HTML/CSS, без JavaScript, збірки, серверної логіки та бібліотек. Коментарі в коді — українською.

- index.html / en.html — головна (UA/EN). Один портрет, блок про себе, навігація, три відео.
- video.html / video-en.html — відеороботи.
- theater.html / theater-en.html — театр.
- voice.html / voice-en.html — озвучення (включно з прикладом «Голос після дощу»).
- style.css — спільні стилі. assets/ — легкі зображення-постери; відеофайлів немає.

Всі назви, опис, фото і дати у прототипі вигадані для демонстрації. Перед публікацією замініть приклади інформацією та матеріалами Вікторії, приберіть позначки демо. Не публікуйте приватні дані без її дозволу.

## Як змінити відео
У потрібній HTML-сторінці знайдіть коментар «Робота» або «Відеоробота», вставте посилання в source (розкоментуйте приклад) та видаліть напис «Відео ще не додано». Замініть poster на власний файл з assets/. Для прямого MP4 використовуйте доступний HTTPS URL. Відео з ноутбука не буде доступним іншим користувачам, доки його не розміщено онлайн; для великих матеріалів використовуйте відеохостинг/хмарне сховище. Не комітьте великі файли в GitHub.

## Робота на ноутбуці
Відкрийте папку сайту у VS Code, для перегляду відкрийте index.html у браузері. У GitHub Desktop (акаунт Вікторії): File → Clone repository → оберіть її репозиторій. Перед змінами Fetch/Pull, після змін Commit і Push. 
Для публікації з GitHub Free потрібен публічний репозиторій. Після погодження: Settings → Pages → Deploy from a branch → main / (root). index.html має лежати в корені. Усі посилання відносні, усі сторінки відкриваються без JavaScript.
https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop
