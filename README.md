<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Impossible Cow Clicker 2.0</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            text-align: center;
            background-color: #87CEEB; /* Sky blue */
            margin: 0;
            padding: 20px;
            overflow: hidden; /* Prevents scrollbars */
        }
        
        h1 {
            color: #333;
            margin-bottom: 5px;
        }
        
        p {
            color: #555;
            font-size: 1.2rem;
            font-weight: bold;
            margin-bottom: 20px;
        }
        
        #field {
            position: relative;
            width: 80vw;
            height: 70vh;
            /* Grass texture using CSS gradients */
            background-color: #4CAF50;
            background-image: 
                radial-gradient(circle at 20% 30%, #45a049 4px, transparent 5px),
                radial-gradient(circle at 70% 60%, #3d8c40 5px, transparent 6px),
                linear-gradient(45deg, rgba(0,0,0,0.05) 25%, transparent 25%, transparent 75%, rgba(0,0,0,0.05) 75%, rgba(0,0,0,0.05));
            background-size: 60px 60px, 80px 80px, 20px 20px;
            margin: 0 auto;
            border: 8px solid #388E3C;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }
        
        .cow-wrapper {
            position: absolute;
            font-size: 45px;
            cursor: grab;
            user-select: none;
            /* Smooth sliding across the screen */
            transition: top 0.2s cubic-bezier(0.25, 1, 0.5, 1), left 0.2s cubic-bezier(0.25, 1, 0.5, 1);
            width: 50px;
            height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .cow-sprite {
            display: inline-block;
            /* This animation makes them look like they are galloping constantly */
            animation: gallop 0.25s infinite alternate;
            transition: transform 0.1s; /* Smooth flipping when changing direction */
        }

        /* The galloping animation (bobbing and rotating) */
        @keyframes gallop {
            0% { transform: translateY(0px) rotate(-10deg); }
            100% { transform: translateY(-8px) rotate(10deg); }
        }
    </style>
</head>
<body>

    <h1>Impossible Cow Clicker 2.0 🐄</h1>
    <p>Score: <span id="score">0</span></p>

    <div id="field">
        <!-- Cows will be injected here by JavaScript -->
    </div>

    <script>
        const field = document.getElementById('field');
        const numberOfCows = 7; // Change this to add more or fewer cows!
        let score = 0;

        // Start the game by spawning the herd
        for (let i = 0; i < numberOfCows; i++) {
            spawnCow();
        }

        function spawnCow() {
            // Create the wrapper that moves around the screen
            const cowWrapper = document.createElement('div');
            cowWrapper.className = 'cow-wrapper';

            // Create the sprite inside the wrapper that animates
            const cowSprite = document.createElement('div');
            cowSprite.className = 'cow-sprite';
            cowSprite.innerText = '🐄';

            cowWrapper.appendChild(cowSprite);
            field.appendChild(cowWrapper);

            // Give them a random starting position
            randomizePosition(cowWrapper, true);

            // Add the run away triggers
            cowWrapper.addEventListener('mouseover', () => runAway(cowWrapper));
            cowWrapper.addEventListener('touchstart', (e) => {
                e.preventDefault(); 
                runAway(cowWrapper);
            });

            // The impossible click logic
            cowWrapper.addEventListener('click', () => {
                score++;
                document.getElementById('score').innerText = score;
                alert("Wait, you actually caught one?! Ninja reflexes!");
                runAway(cowWrapper);
            });
        }

        function runAway(cowWrapper) {
            randomizePosition(cowWrapper, false);
        }

        function randomizePosition(cowWrapper, isInitialSpawn) {
            const fieldRect = field.getBoundingClientRect();
            const cowSize = 50; // Approximate size of the cow

            const maxX = fieldRect.width - cowSize;
            const maxY = fieldRect.height - cowSize;

            const randomX = Math.floor(Math.random() * maxX);
            const randomY = Math.floor(Math.random() * maxY);

            // If it's not the first spawn, calculate direction so the cow faces where it's running
            if (!isInitialSpawn) {
                const currentX = parseFloat(cowWrapper.style.left) || 0;
                const sprite = cowWrapper.querySelector('.cow-sprite');
                
                // The cow emoji faces left by default. 
                // If it's moving right (randomX > currentX), we flip it with scaleX(-1).
                if (randomX > currentX) {
                    sprite.style.transform = 'scaleX(-1)'; 
                } else {
                    sprite.style.transform = 'scaleX(1)';
                }
            }

            // Apply the new position
            cowWrapper.style.left = `${randomX}px`;
            cowWrapper.style.top = `${randomY}px`;
        }
    </script>
</body>
</html>
