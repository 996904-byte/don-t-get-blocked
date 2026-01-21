<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My GitHub Game lukeisntcool</lukestinky>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>My GitHub Arcade</h1>
        <p>Free web games hosted on GitHub Pages</p>
    </header>

    <main class="game-grid" id="game-container">
        <!-- Games will be added here by JavaScript -->
    </main>

    <footer>
        <p>© 2026 My Game Site | Built with HTML/CSS/JS</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
body {
    background-color: #1a1a2e;
    color: white;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    margin: 0;
    text-align: center;
}

header {
    padding: 2rem;
    background: #16213e;
}

.game-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    padding: 40px;
}

.game-card {
    background: #0f3460;
    padding: 20px;
    border-radius: 15px;
    transition: transform 0.3s;
    border: 2px solid transparent;
}

.game-card:hover {
    transform: translateY(-10px);
    border-color: #e94560;
}

.play-btn {
    display: inline-block;
    margin-top: 10px;
    padding: 10px 20px;
    background: #e94560;
    color: white;
    text-decoration: none;
    border-radius: 5px;
    font-weight: bold;
title: "Snake Master",
        description: "Classic retro snake game.",
        link: "https://your-username.github.io"
    },
    {
        title: "Space Dodger",
        description: "Avoid the falling asteroids!",
        link: "https://your-username.github.io"
    }
];

const container = document.getElementById('game-container');

games.forEach(game => {
    const card = `
        <div class="game-card">
            <h3>${game.title}</h3>
            <p>${game.description}</p>
            <a href="${game.link}" class="play-btn">PLAY NOW</a>
        </div>
    `;
    container.innerHTML += card;
});
