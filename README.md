# Cerise2.0
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com">
    <script src="https://cdn.jsdelivr.net"></script>
    <title>Para ti ❤️</title>
    <style>
        body { 
            display: flex; 
            flex-direction: column; 
            align-items: center; 
            justify-content: center; 
            height: 100vh; 
            margin: 0; 
            background-color: #ffebee; 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            overflow: hidden; 
        }
        .question h1 { 
            color: #c2185b; 
            text-align: center; 
            margin-bottom: 2rem; 
            font-weight: bold;
        }
        .message { 
            display: none; 
            text-align: center; 
            animation: fadeIn 1s;
        }
        .message h1 { 
            color: #d32f2f; 
            font-size: 3rem; 
            font-weight: bold;
        }
        .image img { 
            width: 180px; 
            margin-top: 20px; 
            filter: drop-shadow(0 5px 15px rgba(0,0,0,0.1));
        }
        .btn { 
            width: 120px; 
            font-weight: bold; 
            border-radius: 50px; 
            padding: 12px;
            transition: transform 0.2s;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }
        .btn-success:hover { transform: scale(1.1); }
        .no { position: absolute; } /* Importante para el movimiento */

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <div class="question" id="q-container">
        <h1>¿Quieres ser mi novia otra vez?</h1>
        <div class="d-flex justify-content-center" style="gap: 30px;">
            <button type="button" class="btn btn-success yes">¡SÍ!</button>
            <button type="button" class="btn btn-danger no" id="btn-no">No</button>
        </div>
    </div>

    <div class="message" id="m-container">
        <h1>¡SABÍA QUE DIRÍAS QUE SÍ! 😍</h1>
        <h3>Te amo demasiado</h3>
        <div class="image">
            <img src="https://upload.wikimedia.org" alt="Corazón">
        </div>
    </div>

    <script>
        const yesBtn = document.querySelector('.yes');
        const noBtn = document.getElementById('btn-no');
        const message = document.getElementById('m-container');
        const question = document.getElementById('q-container');

        // Función para el éxito
        yesBtn.addEventListener('click', () => { 
            question.style.display = 'none'; 
            message.style.display = 'block'; 
            
            // Efecto de Confeti
            confetti({
                particleCount: 150,
                spread: 70,
                origin: { y: 0.6 },
                colors: ['#ff0000', '#ff69b4', '#ffffff']
            });
        });

        // Función para mover el botón No
        function moveNo() {
            // Calculamos límites para que no se salga de la pantalla
            const padding = 50;
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth - padding);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight - padding);
            
            noBtn.style.left = x + 'px';
            noBtn.style.top = y + 'px';
        }

        // Eventos para el botón escurridizo
        noBtn.addEventListener('mouseover', moveNo);
        noBtn.addEventListener('touchstart', (e) => { 
            e.preventDefault(); 
            moveNo(); 
        });
    </script>
</body>
</html>
