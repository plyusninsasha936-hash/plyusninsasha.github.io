<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Подсказка Леса</title>
    <style>
        body {
            background-color: #2c3e50; /* Тёмный фон */
            color: #ecf0f1; /* Светлый текст */
            font-family: 'Courier New', monospace;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }
        .container {
            background-color: #34495e; /* Цвет "бумаги" */
            border: 3px solid #2980b9; /* Синяя рамка */
            border-radius: 10px;
            padding: 30px;
            width: 100%;
            max-width: 500px;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3);
        }
        h1 {
            color: #e74c3c; /* Красный заголовок */
            text-align: center;
            margin-top: 0;
        }
        .content {
            background-color: #2ecc71; /* Цвет "пергамента" */
            padding: 25px;
            border-radius: 8px;
            margin-top: 20px;
        }
        .content p {
             text-indent: 20px;
             font-size: 1.1em;
        }
        .qr-section {
            margin-top: 40px;
            text-align: center;
        }
        .qr-section h2 {
             color: #f1c40f; /* Жёлтый заголовок для QR */
             margin-bottom: 15px;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Фрагмент Древней Карты</h1>
        
        <div class="content">
            <p>Приветствую, путники. Я — Тень Старого Методиста. Вы прошли первое испытание, но путь ваш только начинается.</p>
            
            <p>Чтобы найти дорогу к "Тропе Методических Ошибок", не ищите лёгких путей. Лес прячет свои секреты там, где их меньше всего ждут. Подсказка кроется в самой очевидной лжи.</p>
            
             <p>Помните вопрос на Пороге? О главном ресурсе учителя? Ответ был близок, но вы смотрели не в ту сторону. Истинный ресурс — не то, что у вас *есть*, а то, что вы *делаете*, когда этого ресурса нет.</p>
            
             <p>Ищите ответ в тишине между уроками и в шуме перемен.</p>
        </div>

        <!-- Секция для QR-кода -->
        <div class="qr-section">
            <h2>Сканируй, чтобы вернуться</h2>
            
             <div id="qrcode" style="display: flex; justify-content: center;">
