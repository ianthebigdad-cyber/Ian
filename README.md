<!DOCTYPE html>
<html>
<head>
  <title>Cubs vs Cubs 2016</title>
  <style>
    body {
      font-family: Arial;
      text-align: center;
      background: #0b3d91;
      color: white;
    }
    button {
      padding: 10px 20px;
      font-size: 18px;
      margin: 10px;
      cursor: pointer;
    }
    #game {
      margin-top: 20px;
    }
  </style>
</head>
<body>

<h1>⚾ Cubs vs Cubs 2016</h1>
<h2 id="score">Modern Cubs: 0 | 2016 Cubs: 0</h2>
<h3 id="inning">Inning: 1</h3>
<h3 id="result">Press Swing to start!</h3>

<div id="game">
  <button onclick="swing()">Swing</button>
  <button onclick="pitch()">Pitch</button>
</div>

<script>
let modernScore = 0;
let oldScore = 0;
let inning = 1;
let turn = "bat"; // bat or pitch

function updateDisplay(text) {
  document.getElementById("score").innerText =
    "Modern Cubs: " + modernScore + " | 2016 Cubs: " + oldScore;
  document.getElementById("inning").innerText = "Inning: " + inning;
  document.getElementById("result").innerText = text;
}

function swing() {
  if (turn !== "bat") {
    updateDisplay("Wait for pitching!");
    return;
  }

  let outcome = Math.random();

  if (outcome < 0.5) {
    updateDisplay("Strike! ⚾");
  } else if (outcome < 0.8) {
    modernScore++;
    updateDisplay("Hit! +1 run 🎉");
  } else {
    modernScore += 2;
    updateDisplay("HOME RUN!! 💥💥");
  }

  turn = "pitch";
}

function pitch() {
  if (turn !== "pitch") {
    updateDisplay("Swing first!");
    return;
  }

  let outcome = Math.random();

  if (outcome < 0.5) {
    updateDisplay("Strikeout! 🔥");
  } else if (outcome < 0.8) {
    oldScore++;
    updateDisplay("2016 Cubs score! ⚾");
  } else {
    oldScore += 2;
    updateDisplay("2016 Cubs HOME RUN!! 💥");
  }

  inning++;
  turn = "bat";

  if (inning > 9) {
    endGame();
  }
}

function endGame() {
  let winner = "";

  if (modernScore > oldScore) {
    winner = "Modern Cubs Win! 🏆";
  } else if (oldScore > modernScore) {
    winner = "2016 Cubs Win! 🏆";
  } else {
    winner = "It's a tie!";
  }

  updateDisplay(winner + " Final Score!");
}
</script>

</body>
</html>
