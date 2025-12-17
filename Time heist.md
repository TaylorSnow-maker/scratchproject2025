<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Time‑Loop Number Heist</title>
  <style>
    body {
      font-family: system-ui, sans-serif;
      background: linear-gradient(135deg, #1e1e2f, #2e2e48);
      color: #f5f5f5;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }

    .game {
      background: rgba(0, 0, 0, 0.35);
      padding: 24px 28px;
      border-radius: 16px;
      width: 340px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.4);
    }

    h1 {
      text-align: center;
      margin-top: 0;
      font-size: 1.5rem;
    }

    p {
      font-size: 0.95rem;
      line-height: 1.4;
    }

    input {
      width: 100%;
      padding: 10px;
      border-radius: 8px;
      border: none;
      margin-top: 10px;
      font-size: 1rem;
    }

    button {
      width: 100%;
      padding: 10px;
      margin-top: 12px;
      border-radius: 8px;
      border: none;
      background: #5b6cff;
      color: white;
      font-size: 1rem;
      cursor: pointer;
    }

    button:hover {
      background: #4858e6;
    }

    .status {
      margin-top: 14px;
      min-height: 40px;
      font-size: 0.9rem;
    }

    .meta {
      margin-top: 10px;
      font-size: 0.8rem;
      opacity: 0.8;
    }
  </style>
</head>
<body>
  <!--
    Time‑Loop Number Heist
    Created in collaboration with AI.
    Initial structure and logic were AI‑assisted, then customized by the student:
    – Game concept and story added
    – Guess feedback logic modified
    – UI styling and layout customized
    – Difficulty scaling and reset behavior adjusted
  -->

  <div class="game">
    <h1>⏳ Time‑Loop Heist</h1>
    <p>
      You’re trapped in a time loop trying to crack a vault code.
      Guess the secret number before time resets.
    </p>

    <input id="guessInput" type="number" placeholder="Enter a number (1–100)">
    <button onclick="makeGuess()">Submit Guess</button>

    <div class="status" id="status"></div>
    <div class="meta" id="meta"></div>
  </div>

  <script>
    // Core game state
    let secretNumber = generateNumber();
    let attemptsLeft = 7;
    let loopsSurvived = 0;

    function generateNumber() {
      // I made the range explicit instead of magic numbers later
      return Math.floor(Math.random() * 100) + 1;
    }

    function makeGuess() {
      const input = document.getElementById('guessInput');
      const status = document.getElementById('status');
      const meta = document.getElementById('meta');

      const guess = Number(input.value);

      if (!guess || guess < 1 || guess > 100) {
        status.textContent = '⚠️ Enter a number between 1 and 100.';
        return;
      }

      attemptsLeft--;

      if (guess === secretNumber) {
        loopsSurvived++;
        status.textContent = `✅ Vault cracked! Time resets…`;
        resetLoop(true);
      } else if (attemptsLeft === 0) {
        status.textContent = `⛔ Time loop reset. The code was ${secretNumber}.`;
        resetLoop(false);
      } else if (guess < secretNumber) {
        status.textContent = '⬆️ Too low.';
      } else {
        status.textContent = '⬇️ Too high.';
      }

      meta.textContent = `Attempts left: ${attemptsLeft} | Loops survived: ${loopsSurvived}`;
      input.value = '';
    }

    function resetLoop(success) {
      // Short delay so the player can read the message
      setTimeout(() => {
        secretNumber = generateNumber();
        attemptsLeft = success ? 6 : 7; // subtle difficulty tweak
        document.getElementById('meta').textContent =
          `Attempts left: ${attemptsLeft} | Loops survived: ${loopsSurvived}`;
        document.getElementById('status').textContent = '🔁 New loop started.';
      }, 1200);
    }
  </script>
</body>
</html>
