ARENA 3D ONLINE — ROOT DEPLOYMENT (NO public FOLDER)

У корені GitHub-репозиторію мають лежати:
- index.html
- server.js
- package.json
- README.txt (необов'язково)

Папка public НЕ потрібна. Сервер віддає гру безпосередньо з кореня репозиторію.

DEPLOY ON RENDER:
1. Завантаж усі ці файли прямо в ROOT GitHub-репозиторію.
2. У Render вибери New + -> Web Service та під'єднай цей GitHub-репозиторій.
3. Runtime: Node.
4. Build Command: npm install
5. Start Command: npm start
6. Натисни Deploy і дочекайся завершення.
7. Відкрий адресу Render (https://....onrender.com), а не index.html як локальний файл.

Перевірка:
- Відкрий https://ТВОЯ-АДРЕСА/health — має показати JSON на кшталт {"ok":true,"rooms":0}.
- Потім відкрий головну адресу сайту — має завантажитися Arena 3D.

ВАЖЛИВО:
- Онлайн-каталог кімнат зберігається в пам'яті сервера і очищається після перезапуску Render.
- Для справжньої перевірки мультиплеєра відкрий гру у двох різних браузерах/пристроях.
