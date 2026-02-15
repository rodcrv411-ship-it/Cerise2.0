<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css">
    <title>Para ti</title>
    <style>
        body { display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; margin: 0; background-color: #ffebee; font-family: sans-serif; overflow: hidden; }
        .question h1 { color: #c2185b; text-align: center; margin-bottom: 2rem; padding: 20px; }
        .message { display: none; text-align: center; }
        .message h1 { color: #d32f2f; font-size: 2.5rem; }
        .image img { width: 150px; margin-top: 20px; }
        .but { width: 100px; font-weight: bold; border-radius: 50px; transition: 0.1s; position: relative; }
    </style>
</head>
<body>
    <div class="question" id="q-container">
        <h1>¿Quieres ser mi novia otra vez?</h1>
        <div class="d-flex justify-content-center" style="gap: 20px;">
            <button type="button" class="btn btn-success yes">Sí</button>
            <button type="button" class="btn btn-danger no">No</button>
        </div>
    </div>
    <div class="message" id="m-container">
        <h1>CHII, te amooo</h1>
        <div class="image">
            <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/35/Emoji_u2665.svg/1200px-Emoji_u2665.svg.png">
        </div>
    </div>
    <script>
        const yesBtn = document.querySelector('.yes');
        const noBtn = document.querySelector('.no');
        const message = document.querySelector('.message');
        const question = document.querySelector('.question');
        yesBtn.addEventListener('click', () => { question.style.display = 'none'; message.style.display = 'block'; });
        function moveNo() {
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
            noBtn.style.position = 'absolute';
            noBtn.style.left = x + 'px';
            noBtn.style.top = y + 'px';
        }
        noBtn.addEventListener('mouseover', moveNo);
        noBtn.addEventListener('touchstart', (e) => { e.preventDefault(); moveNo(); });
    </script>
</body>
</html>
