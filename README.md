# tetris-neon-online
Game Tetris
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tetris Neon Online</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&display=swap" rel="stylesheet">
</head>
<body>
    <div class="container">
        <h1 class="game-title">TETRIS NEON</h1>
        
        <div class="game-modes">
            <button class="mode-btn" onclick="startGame()">
                <span>🎮</span>
                Start Game
            </button>
        </div>

        <div class="game-area" id="gameArea" style="display: none;">
            <div class="game-board">
                <canvas id="gameCanvas" width="300" height="600"></canvas>
                <div class="game-info">
                    <div class="score-section">
                        <h3>SCORE</h3>
                        <div id="score">0</div>
                    </div>
                    <div class="level-section">
                        <h3>LEVEL</h3>
                        <div id="level">1</div>
                    </div>
                    <div class="lines-section">
                        <h3>LINES</h3>
                        <div id="lines">0</div>
                    </div>
                </div>
                <div class="next-piece">
                    <h3>NEXT</h3>
                    <canvas id="nextCanvas" width="120" height="120"></canvas>
                </div>
            </div>

            <div class="controls">
                <button class="control-btn" onclick="toggleMusic()">🎵</button>
                <button class="control-btn" onclick="pauseGame()">⏸️</button>
                <button class="control-btn" onclick="restartGame()">🔄</button>
            </div>
        </div>

        <div class="instructions">
            <h3>Controls:</h3>
            <p>← → Move | ↓ Drop | ↑ Rotate | Space: Hard Drop</p>
        </div>
    </div>

    <audio id="bgMusic" loop>
        <source src="https://www.soundjay.com/misc/sounds/tetris-gameboy.mp3" type="audio/mpeg">
    </audio>

    <script src="game.js"></script>
    <script src="music.js"></script>
</body>
</html>
