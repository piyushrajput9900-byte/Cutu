<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Mahu ❤️</title>
    <style>
        body {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background-color: #ffe4e1;
            font-family: 'Arial', sans-serif;
            text-align: center;
            overflow: hidden;
        }

        .container {
            padding: 25px;
            background: rgba(255, 255, 255, 0.9);
            border-radius: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            max-width: 400px;
            transition: all 0.3s ease;
        }

        h1 { color: #ff4d6d; font-size: 1.8rem; margin: 15px 0; }
        
        /* Fallback styling if image fails */
        .gif-box {
            min-height: 200px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 80px;
        }

        .gif-box img {
            width: 220px;
            border-radius: 15px;
        }

        .btn-group {
            display: flex;
            justify-content: center;
            gap: 15px;
            align-items: center;
            margin-top: 20px;
            min-height: 80px;
        }

        button {
            padding: 12px 28px;
            font-size: 1.1rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: transform 0.2s ease-in-out;
        }

        #yesBtn { background-color: #ff4d6d; color: white; box-shadow: 0 4px 10px rgba(255,77,109,0.3); }
        #noBtn { background-color: #9e9e9e; color: white; position: relative; }

        .hidden { display: none; }
    </style>
</head>
<body>

    <div id="quiz-container" class="container">
        <div class="gif-box" id="gif-wrap">
            <img id="main-gif" src="https://i.imgur.com/6U8T0Y4.gif" alt="Please" onerror="this.parentElement.innerHTML='🥺'">
        </div>
        <h1>Will you be my Valentine, Mahu? 🌹</h1>
        <div class="btn-group">
            <button id="yesBtn">Yes</button>
            <button id="noBtn">No</button>
        </div>
    </div>

    <div id="success-screen" class="container hidden">
        <div class="gif-box">
            <img src="https://i.imgur.com/970K5K3.gif" alt="Happy" onerror="this.parentElement.innerHTML='❤️'">
        </div>
        <h1 style="color: #d81b60;">Yay! I knew you'd say yes, Mahu! ❤️</h1>
    </div>

    <script>
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        const quizContainer = document.getElementById('quiz-container');
        const successScreen = document.getElementById('success-screen');

        let clickCount = 0;
        const phrases = ["No", "Are you sure, Mahu?", "Piyush will be sad...", "Think again!", "Last chance!", "Pretty please?"];

        noBtn.addEventListener('click', () => {
            clickCount++;
            
            // Make Yes button grow
            let size = 1 + (clickCount * 0.4);
            yesBtn.style.transform = `scale(${size})`;

            // Change No button text
            if (clickCount < phrases.length) {
                noBtn.innerText = phrases[clickCount];
            } else {
                noBtn.innerText = "Just click Yes!";
            }

            // Move No button randomly
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth - 20);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight - 20);
            noBtn.style.position = 'fixed';
            noBtn.style.left = x + 'px';
            noBtn.style.top = y + 'px';
        });

        yesBtn.addEventListener('click', () => {
            quizContainer.classList.add('hidden');
            successScreen.classList.remove('hidden');
        });
    </script>
</body>
</html>
