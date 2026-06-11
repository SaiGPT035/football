<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Football Goal Rush</title>

  <style>
    * {
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background: linear-gradient(#57a8e5 0%, #bce8ff 45%, #43a047 46%, #1b7d32 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      color: white;
      overflow: hidden;
    }

    .game-container {
      width: min(920px, 96vw);
      text-align: center;
      position: relative;
    }

    h1 {
      margin: 0 0 8px;
      text-shadow: 2px 3px #155724;
    }

    .subtitle {
      margin-bottom: 14px;
      font-size: 15px;
    }

    .scoreboard {
      display: flex;
      justify-content: space-around;
      gap: 8px;
      background: rgba(0, 0, 0, 0.65);
      border-radius: 14px;
      padding: 12px;
      margin-bottom: 12px;
      font-weight: bold;
    }

    .pitch {
      position: relative;
      height: 480px;
      border: 5px solid rgba(255, 255, 255, 0.75);
      border-radius: 16px;
      overflow: hidden;
      background:
        repeating-linear-gradient(
          90deg,
          #228b3b 0,
          #228b3b 85px,
          #2e9b47 85px,
          #2e9b47 170px
        );
    }

    .goal {
      position: absolute;
      width: 64%;
      height: 42%;
      left: 18%;
      top: 34px;
      border: 8px solid white;
      border-bottom-width: 10px;
      background:
        repeating-linear-gradient(
          0deg,
          transparent 0,
          transparent 26px,
          rgba(255, 255, 255, 0.45) 27px,
          rgba(255, 255, 255, 0.45) 29px
        ),
        repeating-linear-gradient(
          90deg,
          transparent 0,
          transparent 33px,
          rgba(255, 255, 255, 0.45) 34px,
          rgba(255, 255, 255, 0.45) 36px
        );
    }

    .keeper {
      position: absolute;
      left: 50%;
      top: 170px;
      transform: translateX(-50%);
      font-size: 78px;
      transition: all 0.55s ease;
      z-index: 4;
    }

    .ball {
      position: absolute;
      left: 50%;
      bottom: 70px;
      transform: translateX(-50%);
      font-size: 58px;
      transition: all 0.65s cubic-bezier(0.2, 0.9, 0.35, 1);
      z-index: 5;
    }

    .golden-ball {
      filter: drop-shadow(0 0 12px gold);
    }

    .message {
      position: absolute;
      width: 100%;
      top: 245px;
      font-size: 30px;
      font-weight: bold;
      text-shadow: 2px 2px #222;
      z-index: 6;
      pointer-events: none;
    }

    .controls {
      margin-top: 12px;
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 9px;
    }

    button {
      border: none;
      border-radius: 10px;
      padding: 11px 15px;
      font-size: 15px;
      font-weight: bold;
      cursor: pointer;
      background: white;
      color: #155724;
      transition: 0.2s;
    }

    button:hover {
      transform: scale(1.06);
      background: #fff8b5;
    }

    button:disabled {
      opacity: 0.55;
      cursor: not-allowed;
      transform: none;
    }

    .restart {
      background: #ffd54f;
      color: #303030;
    }

    .instructions {
      margin-top: 10px;
      font-size: 14px;
      background: rgba(0, 0, 0, 0.32);
      display: inline-block;
      padding: 7px 12px;
      border-radius: 10px;
    }

    @media (max-width: 600px) {
      .pitch {
        height: 410px;
      }

      .goal {
        width: 80%;
        left: 10%;
      }

      .keeper {
        top: 155px;
        font-size: 64px;
      }

      .ball {
        bottom: 58px;
      }

      .message {
        top: 238px;
        font-size: 25px;
      }

      button {
        padding: 10px 12px;
        font-size: 13px;
      }
    }
  </style>
</head>

<body>
  <main class="game-container">
    <h1>⚽ Football Goal Rush</h1>
    <div class="subtitle">Score as many goals as possible before the timer ends!</div>

    <section class="scoreboard">
      <div>Score: <span id="score">0</span></div>
      <div>Time: <span id="time">45</span>s</div>
      <div>Streak: <span id="streak">0</span> 🔥</div>
      <div>Best: <span id="best">0</span></div>
    </section>

    <section class="pitch">
      <div class="goal"></div>
      <div id="keeper" class="keeper">🧤</div>
      <div id="ball" class="ball">⚽</div>
      <div id="message" class="message">Choose your shot!</div>
    </section>

    <section class="controls">
      <button onclick="shoot('top-left')">↖ Top Left</button>
      <button onclick="shoot('top-right')">↗ Top Right</button>
      <button onclick="shoot('bottom-left')">↙ Bottom Left</button>
      <button onclick="shoot('bottom-right')">↘ Bottom Right</button>
      <button onclick="shoot('centre')">⬆ Centre</button>
      <button class="restart" onclick="startGame()">Restart Game</button>
    </section>

    <div class="instructions">
      Keyboard controls: Q = top left, E = top right, Z = bottom left,
      C = bottom right, Space = centre
    </div>
  </main>

  <script>
    const ball = document.getElementById("ball");
    const keeper = document.getElementById("keeper");
    const message = document.getElementById("message");
    const scoreText = document.getElementById("score");
    const streakText = document.getElementById("streak");
    const timeText = document.getElementById("time");
    const bestText = document.getElementById("best");
    const shotButtons = document.querySelectorAll(".controls button:not(.restart)");

    const positions = {
      "top-left": {
        ball: { left: "30%", bottom: "315px" },
        keeper: { left: "31%", top: "95px", rotate: "-25deg" }
      },
      "top-right": {
        ball: { left: "70%", bottom: "315px" },
        keeper: { left: "69%", top: "95px", rotate: "25deg" }
      },
      "bottom-left": {
        ball: { left: "28%", bottom: "230px" },
        keeper: { left: "29%", top: "170px", rotate: "-55deg" }
      },
      "bottom-right": {
        ball: { left: "72%", bottom: "230px" },
        keeper: { left: "71%", top: "170px", rotate: "55deg" }
      },
      centre: {
        ball: { left: "50%", bottom: "285px" },
        keeper: { left: "50%", top: "125px", rotate: "0deg" }
      }
    };

    let score = 0;
    let streak = 0;
    let timeLeft = 45;
    let gameActive = false;
    let readyForShot = true;
    let timer;
    let goldenBall = false;
    let bestScore = Number(localStorage.getItem("footballGoalRushBest")) || 0;

    bestText.textContent = bestScore;

    function setButtonsDisabled(disabled) {
      shotButtons.forEach(button => {
        button.disabled = disabled;
      });
    }

    function randomPosition() {
      const keys = Object.keys(positions);
      return keys[Math.floor(Math.random() * keys.length)];
    }

    function resetPlayers() {
      ball.style.left = "50%";
      ball.style.bottom = "70px";
      ball.style.transform = "translateX(-50%)";
      keeper.style.left = "50%";
      keeper.style.top = "170px";
      keeper.style.transform = "translateX(-50%) rotate(0deg)";

      goldenBall = Math.random() < 0.18;
      ball.textContent = goldenBall ? "🟡" : "⚽";
      ball.classList.toggle("golden-ball", goldenBall);

      readyForShot = true;
      setButtonsDisabled(false);
      message.textContent = goldenBall
        ? "Golden ball! Score for bonus points!"
        : "Choose your shot!";
    }

    function startGame() {
      clearInterval(timer);

      score = 0;
      streak = 0;
      timeLeft = 45;
      gameActive = true;
      readyForShot = true;

      scoreText.textContent = score;
      streakText.textContent = streak;
      timeText.textContent = timeLeft;

      resetPlayers();

      timer = setInterval(() => {
        timeLeft -= 1;
        timeText.textContent = timeLeft;

        if (timeLeft <= 0) {
          endGame();
        }
      }, 1000);
    }

    function shoot(direction) {
      if (!gameActive || !readyForShot) return;

      readyForShot = false;
      setButtonsDisabled(true);

      const keeperDirection = randomPosition();
      const shot = positions[direction];
      const dive = positions[keeperDirection];

      ball.style.left = shot.ball.left;
      ball.style.bottom = shot.ball.bottom;

      keeper.style.left = dive.keeper.left;
      keeper.style.top = dive.keeper.top;
      keeper.style.transform =
        `translateX(-50%) rotate(${dive.keeper.rotate})`;

      const isGoal = direction !== keeperDirection;

      setTimeout(() => {
        if (isGoal) {
          streak += 1;

          const streakBonus = streak >= 3 ? 1 : 0;
          const goldenBonus = goldenBall ? 3 : 0;
          const points = 1 + streakBonus + goldenBonus;

          score += points;

          if (goldenBall) {
            message.textContent = `🌟 Golden goal! +${points} points`;
          } else if (streak >= 3) {
            message.textContent = `🔥 Goal streak! +${points} points`;
          } else {
            message.textContent = "⚽ Gooooal!";
          }
        } else {
          streak = 0;
          message.textContent = "🧤 Great save!";
        }

        scoreText.textContent = score;
        streakText.textContent = streak;
      }, 520);

      setTimeout(() => {
        if (gameActive) resetPlayers();
      }, 1250);
    }

    function endGame() {
      clearInterval(timer);
      gameActive = false;
      readyForShot = false;
      setButtonsDisabled(true);

      if (score > bestScore) {
        bestScore = score;
        localStorage.setItem("footballGoalRushBest", bestScore);
        bestText.textContent = bestScore;
        message.textContent = `🏆 New record: ${score} points!`;
      } else {
        message.textContent = `⏱ Full time! Final score: ${score}`;
      }
    }

    document.addEventListener("keydown", event => {
      const key = event.key.toLowerCase();

      if (key === "q") shoot("top-left");
      if (key === "e") shoot("top-right");
      if (key === "z") shoot("bottom-left");
      if (key === "c") shoot("bottom-right");

      if (event.code === "Space") {
        event.preventDefault();
        shoot("centre");
      }
    });

    startGame();
  </script>
</body>
</html>
