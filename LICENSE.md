
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sky Hopper 2.0</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(#172c50, #476e9b);
  font-family: Arial, sans-serif;
  color: white;
}

.game-container {
  width: min(100%, 420px);
  padding: 12px;
  text-align: center;
}

h1 {
  font-size: 34px;
  color: #ffe16b;
  text-shadow: 3px 3px #5c4820;
  margin: 8px;
}

.stats {
  display: flex;
  justify-content: space-around;
  padding: 10px;
  font-weight: bold;
}

canvas {
  display: block;
  width: 100%;
  border: 4px solid white;
  border-radius: 15px;
  background: #72c8ed;
  touch-action: none;
}

.controls {
  display: flex;
  gap: 10px;
  margin-top: 12px;
}

button {
  flex: 1;
  padding: 13px 8px;
  border: none;
  border-radius: 12px;
  background: #ffcf43;
  color: #493313;
  font-weight: bold;
  font-size: 15px;
  cursor: pointer;
}

button:active {
  transform: scale(.96);
}

.instructions {
  font-size: 13px;
  opacity: .85;
}
</style>
</head>

<body>

<div class="game-container">

<h1>🐤 SKY HOPPER</h1>

<div class="stats">
  <span>🏆 Score: <span id="score">0</span></span>
  <span>⭐ Best: <span id="best">0</span></span>
  <span>🪙 <span id="coins">0</span></span>
</div>

<canvas id="game" width="400" height="600"></canvas>

<div class="controls">
  <button id="start">PLAY</button>
  <button id="pause">PAUSE</button>
  <button id="restart">RESTART</button>
</div>

<p class="instructions">
  Tap the screen or press SPACE to fly.
  Avoid the pipes and collect coins!
</p>

</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const scoreDisplay = document.getElementById("score");
const bestDisplay = document.getElementById("best");
const coinsDisplay = document.getElementById("coins");

let state = "menu";
let score = 0;
let coins = 0;
let frame = 0;
let best = Number(localStorage.getItem("skyBest")) || 0;

bestDisplay.textContent = best;

const bird = {
  x: 95,
  y: 280,
  velocity: 0,
  radius: 15,
  rotation: 0
};

let pipes = [];
let particles = [];
let clouds = [];

function random(min, max) {
  return Math.random() * (max - min) + min;
}

function createClouds() {
  clouds = [];

  for (let i = 0; i < 8; i++) {
    clouds.push({
      x: random(0, 400),
      y: random(40, 300),
      speed: random(.3, .8),
      size: random(15, 27)
    });
  }
}

function reset() {
  bird.y = 280;
  bird.velocity = 0;
  bird.rotation = 0;

  pipes = [];
  particles = [];

  score = 0;
  coins = 0;
  frame = 0;

  updateStats();
}

function updateStats() {
  scoreDisplay.textContent = score;
  coinsDisplay.textContent = coins;
  bestDisplay.textContent = best;
}

function startGame() {
  reset();
  state = "playing";
}

function flap() {
  if (state === "menu") {
    startGame();
    return;
  }

  if (state === "gameover") {
    startGame();
    return;
  }

  if (state === "playing") {
    bird.velocity = -6.5;

    createParticles(
      bird.x - 10,
      bird.y,
      "#fff3a0",
      4
    );
  }
}

function addPipe() {
  const gap = Math.max(120, 165 - score * 1.5);
  const top = random(65, 350 - gap);

  pipes.push({
    x: 410,
    width: 58,
    top: top,
    bottom: top + gap,
    passed: false,
    coinTaken: false,
    coinY: top + gap / 2
  });
}

function createParticles(x, y, color, amount) {
  for (let i = 0; i < amount; i++) {
    particles.push({
      x,
      y,
      vx: random(-2, 2),
      vy: random(-2, 2),
      life: 30,
      color
    });
  }
}

function updateParticles() {
  particles.forEach(p => {
    p.x += p.vx;
    p.y += p.vy;
    p.life--;
  });

  particles = particles.filter(p => p.life > 0);
}

function updateClouds() {
  clouds.forEach(cloud => {
    cloud.x -= cloud.speed;

    if (cloud.x < -60) {
      cloud.x = 440;
      cloud.y = random(40, 300);
    }
  });
}

function update() {
  updateClouds();
  updateParticles();

  if (state !== "playing") return;

  frame++;

  // Bird physics
  bird.velocity += .36;
  bird.y += bird.velocity;

  bird.rotation = Math.min(
    .8,
    Math.max(-.5, bird.velocity * .07)
  );

  // Generate obstacles
  if (frame % 95 === 0) {
    addPipe();
  }

  const speed = 2.5 + Math.min(score * .06, 2);

  pipes.forEach(pipe => {
    pipe.x -= speed;

    // Scoring
    if (!pipe.passed && pipe.x + pipe.width < bird.x) {
      pipe.passed = true;
      score++;

      updateStats();

      if (score > best) {
        best = score;
        localStorage.setItem("skyBest", best);
        updateStats();
      }
    }

    // Collision
    const horizontal =
      bird.x + bird.radius > pipe.x &&
      bird.x - bird.radius < pipe.x + pipe.width;

    const vertical =
      bird.y - bird.radius < pipe.top ||
      bird.y + bird.radius > pipe.bottom;

    if (horizontal && vertical) {
      endGame();
    }

    // Coin collection
    if (!pipe.coinTaken) {
      const dx = bird.x - (pipe.x + 29);
      const dy = bird.y - pipe.coinY;

      if (Math.sqrt(dx * dx + dy * dy) < 27) {
        pipe.coinTaken = true;
        coins++;

        createParticles(
          bird.x,
          bird.y,
          "#ffdf42",
          12
        );

        updateStats();
      }
    }
  });

  pipes = pipes.filter(pipe => pipe.x > -80);

  if (bird.y < 0 || bird.y > 565) {
    endGame();
  }
}

function endGame() {
  if (state !== "playing") return;

  state = "gameover";

  createParticles(
    bird.x,
    bird.y,
    "#ffd34e",
    20
  );
}

function drawBackground() {
  const sky = ctx.createLinearGradient(0, 0, 0, 600);
  sky.addColorStop(0, "#65c9f2");
  sky.addColorStop(1, "#b7ecff");

  ctx.fillStyle = sky;
  ctx.fillRect(0, 0, 400, 600);

  // Sun
  ctx.fillStyle = "#fff3a1";
  ctx.beginPath();
  ctx.arc(325, 85, 42, 0, Math.PI * 2);
  ctx.fill();

  // Clouds
  clouds.forEach(cloud => {
    ctx.fillStyle = "rgba(255,255,255,.85)";

    ctx.beginPath();
    ctx.arc(
      cloud.x,
      cloud.y,
      cloud.size,
      0,
      Math.PI * 2
    );

    ctx.arc(
      cloud.x + cloud.size,
      cloud.y - 8,
      cloud.size * .8,
      0,
      Math.PI * 2
    );

    ctx.arc(
      cloud.x + cloud.size * 2,
      cloud.y,
      cloud.size,
      0,
      Math.PI * 2
    );

    ctx.fill();
  });
}

function drawPipes() {
  pipes.forEach(pipe => {
    // Pipe gradient
    const gradient = ctx.createLinearGradient(
      pipe.x,
      0,
      pipe.x + pipe.width,
      0
    );

    gradient.addColorStop(0, "#178d37");
    gradient.addColorStop(.5, "#65d85c");
    gradient.addColorStop(1, "#167b31");

    ctx.fillStyle = gradient;

    // Top pipe
    ctx.fillRect(
      pipe.x,
      0,
      pipe.width,
      pipe.top
    );

    // Top cap
    ctx.fillRect(
      pipe.x - 5,
      pipe.top - 19,
      pipe.width + 10,
      19
    );

    // Bottom pipe
    ctx.fillRect(
      pipe.x,
      pipe.bottom,
      pipe.width,
      600 - pipe.bottom
    );

    // Bottom cap
    ctx.fillRect(
      pipe.x - 5,
      pipe.bottom,
      pipe.width + 10,
      19
    );

    // Coin
    if (!pipe.coinTaken) {
      ctx.fillStyle = "#ffcb35";

      ctx.beginPath();
      ctx.arc(
        pipe.x + 29,
        pipe.coinY,
        11,
        0,
        Math.PI * 2
      );

      ctx.fill();

      ctx.strokeStyle = "#d88b00";
      ctx.lineWidth = 3;
      ctx.stroke();

      ctx.fillStyle = "#fff5ae";
      ctx.font = "bold 12px Arial";
      ctx.textAlign = "center";
      ctx.fillText(
        "$",
        pipe.x + 29,
        pipe.coinY + 4
      );
    }
  });
}

function drawBird() {
  ctx.save();

  ctx.translate(bird.x, bird.y);
  ctx.rotate(bird.rotation);

  // Body
  ctx.fillStyle = "#ffd43b";
  ctx.beginPath();
  ctx.ellipse(0, 0, 19, 15, 0, 0, Math.PI * 2);
  ctx.fill();

  // Wing
  ctx.fillStyle = "#f2a900";

  ctx.beginPath();
  ctx.ellipse(
    -6,
    4 + Math.sin(frame * .35) * 3,
    10,
    6,
    -.3,
    0,
    Math.PI * 2
  );

  ctx.fill();

  // Eye
  ctx.fillStyle = "white";
  ctx.beginPath();
  ctx.arc(8, -6, 6, 0, Math.PI * 2);
  ctx.fill();

  ctx.fillStyle = "#222";
  ctx.beginPath();
  ctx.arc(10, -6, 2.5, 0, Math.PI * 2);
  ctx.fill();

  // Beak
  ctx.fillStyle = "#ff812b";
  ctx.beginPath();
  ctx.moveTo(15, 0);
  ctx.lineTo(27, 4);
  ctx.lineTo(15, 8);
  ctx.fill();

  ctx.restore();
}

function drawParticles() {
  particles.forEach(p => {
    ctx.globalAlpha = p.life / 30;
    ctx.fillStyle = p.color;

    ctx.beginPath();
    ctx.arc(p.x, p.y, 4, 0, Math.PI * 2);
    ctx.fill();
  });

  ctx.globalAlpha = 1;
}

function drawGround() {
  ctx.fillStyle = "#9dce57";
  ctx.fillRect(0, 575, 400, 25);

  ctx.fillStyle = "#e9d69a";
  ctx.fillRect(0, 590, 400, 10);

  ctx.fillStyle = "#72a93a";

  for (let x = 0; x < 400; x += 25) {
    ctx.fillRect(x, 575, 12, 5);
  }
}

function drawOverlay(title, subtitle) {
  ctx.fillStyle = "rgba(0,0,0,.5)";
  ctx.fillRect(25, 205, 350, 175);

  ctx.textAlign = "center";

  ctx.fillStyle = "#ffe16b";
  ctx.font = "bold 32px Arial";
  ctx.fillText(title, 200, 265);

  ctx.fillStyle = "white";
  ctx.font = "18px Arial";
  ctx.fillText(subtitle, 200, 310);
}

function draw() {
  drawBackground();
  drawPipes();
  drawBird();
  drawParticles();
  drawGround();

  if (state === "menu") {
    drawOverlay(
      "SKY HOPPER",
      "Press PLAY to begin!"
    );
  }

  if (state === "paused") {
    drawOverlay(
      "PAUSED",
      "Press PAUSE to continue"
    );
  }

  if (state === "gameover") {
    drawOverlay(
      "GAME OVER!",
      "Score: " + score + " | Tap to retry"
    );
  }
}

function loop() {
  update();
  draw();
  requestAnimationFrame(loop);
}

// Controls
canvas.addEventListener("pointerdown", () => {
  if (state === "paused") return;
  flap();
});

document.addEventListener("keydown", e => {
  if (e.code === "Space") {
    e.preventDefault();

    if (state !== "paused") {
      flap();
    }
  }
});

document.getElementById("start").onclick = () => {
  if (state === "menu" || state === "gameover") {
    startGame();
  }
};

document.getElementById("pause").onclick = () => {
  if (state === "playing") {
    state = "paused";
  } else if (state === "paused") {
    state = "playing";
  }
};

document.getElementById("restart").onclick = startGame;

createClouds();
reset();
loop();

</script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sky Hopper 2.0</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(#172c50, #476e9b);
  font-family: Arial, sans-serif;
  color: white;
}

.game-container {
  width: min(100%, 420px);
  padding: 12px;
  text-align: center;
}

h1 {
  font-size: 34px;
  color: #ffe16b;
  text-shadow: 3px 3px #5c4820;
  margin: 8px;
}

.stats {
  display: flex;
  justify-content: space-around;
  padding: 10px;
  font-weight: bold;
}

canvas {
  display: block;
  width: 100%;
  border: 4px solid white;
  border-radius: 15px;
  background: #72c8ed;
  touch-action: none;
}

.controls {
  display: flex;
  gap: 10px;
  margin-top: 12px;
}

button {
  flex: 1;
  padding: 13px 8px;
  border: none;
  border-radius: 12px;
  background: #ffcf43;
  color: #493313;
  font-weight: bold;
  font-size: 15px;
  cursor: pointer;
}

button:active {
  transform: scale(.96);
}

.instructions {
  font-size: 13px;
  opacity: .85;
}
</style>
</head>

<body>

<div class="game-container">

<h1>🐤 SKY HOPPER</h1>

<div class="stats">
  <span>🏆 Score: <span id="score">0</span></span>
  <span>⭐ Best: <span id="best">0</span></span>
  <span>🪙 <span id="coins">0</span></span>
</div>

<canvas id="game" width="400" height="600"></canvas>

<div class="controls">
  <button id="start">PLAY</button>
  <button id="pause">PAUSE</button>
  <button id="restart">RESTART</button>
</div>

<p class="instructions">
  Tap the screen or press SPACE to fly.
  Avoid the pipes and collect coins!
</p>

</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const scoreDisplay = document.getElementById("score");
const bestDisplay = document.getElementById("best");
const coinsDisplay = document.getElementById("coins");

let state = "menu";
let score = 0;
let coins = 0;
let frame = 0;
let best = Number(localStorage.getItem("skyBest")) || 0;

bestDisplay.textContent = best;

const bird = {
  x: 95,
  y: 280,
  velocity: 0,
  radius: 15,
  rotation: 0
};

let pipes = [];
let particles = [];
let clouds = [];

function random(min, max) {
  return Math.random() * (max - min) + min;
}

function createClouds() {
  clouds = [];

  for (let i = 0; i < 8; i++) {
    clouds.push({
      x: random(0, 400),
      y: random(40, 300),
      speed: random(.3, .8),
      size: random(15, 27)
    });
  }
}

function reset() {
  bird.y = 280;
  bird.velocity = 0;
  bird.rotation = 0;

  pipes = [];
  particles = [];

  score = 0;
  coins = 0;
  frame = 0;

  updateStats();
}

function updateStats() {
  scoreDisplay.textContent = score;
  coinsDisplay.textContent = coins;
  bestDisplay.textContent = best;
}

function startGame() {
  reset();
  state = "playing";
}

function flap() {
  if (state === "menu") {
    startGame();
    return;
  }

  if (state === "gameover") {
    startGame();
    return;
  }

  if (state === "playing") {
    bird.velocity = -6.5;

    createParticles(
      bird.x - 10,
      bird.y,
      "#fff3a0",
      4
    );
  }
}

function addPipe() {
  const gap = Math.max(120, 165 - score * 1.5);
  const top = random(65, 350 - gap);

  pipes.push({
    x: 410,
    width: 58,
    top: top,
    bottom: top + gap,
    passed: false,
    coinTaken: false,
    coinY: top + gap / 2
  });
}

function createParticles(x, y, color, amount) {
  for (let i = 0; i < amount; i++) {
    particles.push({
      x,
      y,
      vx: random(-2, 2),
      vy: random(-2, 2),
      life: 30,
      color
    });
  }
}

function updateParticles() {
  particles.forEach(p => {
    p.x += p.vx;
    p.y += p.vy;
    p.life--;
  });

  particles = particles.filter(p => p.life > 0);
}

function updateClouds() {
  clouds.forEach(cloud => {
    cloud.x -= cloud.speed;

    if (cloud.x < -60) {
      cloud.x = 440;
      cloud.y = random(40, 300);
    }
  });
}

function update() {
  updateClouds();
  updateParticles();

  if (state !== "playing") return;

  frame++;

  // Bird physics
  bird.velocity += .36;
  bird.y += bird.velocity;

  bird.rotation = Math.min(
    .8,
    Math.max(-.5, bird.velocity * .07)
  );

  // Generate obstacles
  if (frame % 95 === 0) {
    addPipe();
  }

  const speed = 2.5 + Math.min(score * .06, 2);

  pipes.forEach(pipe => {
    pipe.x -= speed;

    // Scoring
    if (!pipe.passed && pipe.x + pipe.width < bird.x) {
      pipe.passed = true;
      score++;

      updateStats();

      if (score > best) {
        best = score;
        localStorage.setItem("skyBest", best);
        updateStats();
      }
    }

    // Collision
    const horizontal =
      bird.x + bird.radius > pipe.x &&
      bird.x - bird.radius < pipe.x + pipe.width;

    const vertical =
      bird.y - bird.radius < pipe.top ||
      bird.y + bird.radius > pipe.bottom;

    if (horizontal && vertical) {
      endGame();
    }

    // Coin collection
    if (!pipe.coinTaken) {
      const dx = bird.x - (pipe.x + 29);
      const dy = bird.y - pipe.coinY;

      if (Math.sqrt(dx * dx + dy * dy) < 27) {
        pipe.coinTaken = true;
        coins++;

        createParticles(
          bird.x,
          bird.y,
          "#ffdf42",
          12
        );

        updateStats();
      }
    }
  });

  pipes = pipes.filter(pipe => pipe.x > -80);

  if (bird.y < 0 || bird.y > 565) {
    endGame();
  }
}

function endGame() {
  if (state !== "playing") return;

  state = "gameover";

  createParticles(
    bird.x,
    bird.y,
    "#ffd34e",
    20
  );
}

function drawBackground() {
  const sky = ctx.createLinearGradient(0, 0, 0, 600);
  sky.addColorStop(0, "#65c9f2");
  sky.addColorStop(1, "#b7ecff");

  ctx.fillStyle = sky;
  ctx.fillRect(0, 0, 400, 600);

  // Sun
  ctx.fillStyle = "#fff3a1";
  ctx.beginPath();
  ctx.arc(325, 85, 42, 0, Math.PI * 2);
  ctx.fill();

  // Clouds
  clouds.forEach(cloud => {
    ctx.fillStyle = "rgba(255,255,255,.85)";

    ctx.beginPath();
    ctx.arc(
      cloud.x,
      cloud.y,
      cloud.size,
      0,
      Math.PI * 2
    );

    ctx.arc(
      cloud.x + cloud.size,
      cloud.y - 8,
      cloud.size * .8,
      0,
      Math.PI * 2
    );

    ctx.arc(
      cloud.x + cloud.size * 2,
      cloud.y,
      cloud.size,
      0,
      Math.PI * 2
    );

    ctx.fill();
  });
}

function drawPipes() {
  pipes.forEach(pipe => {
    // Pipe gradient
    const gradient = ctx.createLinearGradient(
      pipe.x,
      0,
      pipe.x + pipe.width,
      0
    );

    gradient.addColorStop(0, "#178d37");
    gradient.addColorStop(.5, "#65d85c");
    gradient.addColorStop(1, "#167b31");

    ctx.fillStyle = gradient;

    // Top pipe
    ctx.fillRect(
      pipe.x,
      0,
      pipe.width,
      pipe.top
    );

    // Top cap
    ctx.fillRect(
      pipe.x - 5,
      pipe.top - 19,
      pipe.width + 10,
      19
    );

    // Bottom pipe
    ctx.fillRect(
      pipe.x,
      pipe.bottom,
      pipe.width,
      600 - pipe.bottom
    );

    // Bottom cap
    ctx.fillRect(
      pipe.x - 5,
      pipe.bottom,
      pipe.width + 10,
      19
    );

    // Coin
    if (!pipe.coinTaken) {
      ctx.fillStyle = "#ffcb35";

      ctx.beginPath();
      ctx.arc(
        pipe.x + 29,
        pipe.coinY,
        11,
        0,
        Math.PI * 2
      );

      ctx.fill();

      ctx.strokeStyle = "#d88b00";
      ctx.lineWidth = 3;
      ctx.stroke();

      ctx.fillStyle = "#fff5ae";
      ctx.font = "bold 12px Arial";
      ctx.textAlign = "center";
      ctx.fillText(
        "$",
        pipe.x + 29,
        pipe.coinY + 4
      );
    }
  });
}

function drawBird() {
  ctx.save();

  ctx.translate(bird.x, bird.y);
  ctx.rotate(bird.rotation);

  // Body
  ctx.fillStyle = "#ffd43b";
  ctx.beginPath();
  ctx.ellipse(0, 0, 19, 15, 0, 0, Math.PI * 2);
  ctx.fill();

  // Wing
  ctx.fillStyle = "#f2a900";

  ctx.beginPath();
  ctx.ellipse(
    -6,
    4 + Math.sin(frame * .35) * 3,
    10,
    6,
    -.3,
    0,
    Math.PI * 2
  );

  ctx.fill();

  // Eye
  ctx.fillStyle = "white";
  ctx.beginPath();
  ctx.arc(8, -6, 6, 0, Math.PI * 2);
  ctx.fill();

  ctx.fillStyle = "#222";
  ctx.beginPath();
  ctx.arc(10, -6, 2.5, 0, Math.PI * 2);
  ctx.fill();

  // Beak
  ctx.fillStyle = "#ff812b";
  ctx.beginPath();
  ctx.moveTo(15, 0);
  ctx.lineTo(27, 4);
  ctx.lineTo(15, 8);
  ctx.fill();

  ctx.restore();
}

function drawParticles() {
  particles.forEach(p => {
    ctx.globalAlpha = p.life / 30;
    ctx.fillStyle = p.color;

    ctx.beginPath();
    ctx.arc(p.x, p.y, 4, 0, Math.PI * 2);
    ctx.fill();
  });

  ctx.globalAlpha = 1;
}

function drawGround() {
  ctx.fillStyle = "#9dce57";
  ctx.fillRect(0, 575, 400, 25);

  ctx.fillStyle = "#e9d69a";
  ctx.fillRect(0, 590, 400, 10);

  ctx.fillStyle = "#72a93a";

  for (let x = 0; x < 400; x += 25) {
    ctx.fillRect(x, 575, 12, 5);
  }
}

function drawOverlay(title, subtitle) {
  ctx.fillStyle = "rgba(0,0,0,.5)";
  ctx.fillRect(25, 205, 350, 175);

  ctx.textAlign = "center";

  ctx.fillStyle = "#ffe16b";
  ctx.font = "bold 32px Arial";
  ctx.fillText(title, 200, 265);

  ctx.fillStyle = "white";
  ctx.font = "18px Arial";
  ctx.fillText(subtitle, 200, 310);
}

function draw() {
  drawBackground();
  drawPipes();
  drawBird();
  drawParticles();
  drawGround();

  if (state === "menu") {
    drawOverlay(
      "SKY HOPPER",
      "Press PLAY to begin!"
    );
  }

  if (state === "paused") {
    drawOverlay(
      "PAUSED",
      "Press PAUSE to continue"
    );
  }

  if (state === "gameover") {
    drawOverlay(
      "GAME OVER!",
      "Score: " + score + " | Tap to retry"
    );
  }
}

function loop() {
  update();
  draw();
  requestAnimationFrame(loop);
}

// Controls
canvas.addEventListener("pointerdown", () => {
  if (state === "paused") return;
  flap();
});

document.addEventListener("keydown", e => {
  if (e.code === "Space") {
    e.preventDefault();

    if (state !== "paused") {
      flap();
    }
  }
});

document.getElementById("start").onclick = () => {
  if (state === "menu" || state === "gameover") {
    startGame();
  }
};

document.getElementById("pause").onclick = () => {
  if (state === "playing") {
    state = "paused";
  } else if (state === "paused") {
    state = "playing";
  }
};

document.getElementById("restart").onclick = startGame;

createClouds();
reset();
loop();

</script>
</body>
</html>
