# Rapid-fire
Lag-free gameplay.💥
​<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Mini Free Fire Game</title>
<style>
  body {
    margin: 0;
    background: #111;
    color: white;
    font-family: Arial;
    overflow: hidden;
  }
  canvas {
    display: block;
    margin: auto;
    background: #222;
    border: 2px solid #0f0;
  }
</style>
</head>
<body>

<canvas id="game" width="360" height="600"></canvas>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let player = { x: 160, y: 500, w: 40, h: 40, speed: 5 };
let bullets = [];
let enemies = [];
let score = 0;
let gameOver = false;
let keys = {};

document.addEventListener("keydown", e => keys[e.key] = true);
document.addEventListener("keyup", e => keys[e.key] = false);

// Shoot
document.addEventListener("keydown", e => {
  if (e.key === " ") {
    bullets.push({ x: player.x + 18, y: player.y, speed: 7 });
  }
});

function drawPlayer() {
  ctx.fillStyle = "#0f0";
  ctx.fillRect(player.x, player.y, player.w, player.h);
}

function drawBullets() {
  ctx.fillStyle = "yellow";
  bullets.forEach(b => ctx.fillRect(b.x, b.y, 4, 10));
}

function drawEnemies() {
  ctx.fillStyle = "red";
  enemies.forEach(e => ctx.fillRect(e.x, e.y, 40, 40));
}

function spawnEnemy() {
  enemies.push({
    x: Math.random() * (canvas.width - 40),
    y: -40,
    speed: 2 + Math.random() * 2
  });
}

function update() {
  if (gameOver) return;

  if (keys["ArrowLeft"]) player.x -= player.speed;
  if (keys["ArrowRight"]) player.x += player.speed;
  if (keys["ArrowUp"]) player.y -= player.speed;
  if (keys["ArrowDown"]) player.y += player.speed;

  bullets.forEach(b => b.y -= b.speed);
  enemies.forEach(e => e.y += e.speed);

  // Bullet vs Enemy
  bullets.for
