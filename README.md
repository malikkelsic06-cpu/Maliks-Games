<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Malik's Learning World 🌎</title>
  <style>
    :root {
      --primary: #3b82f6;
      --primary-dark: #2563eb;
      --bg: #0f172a;
      --card-bg: #1e293b;
      --text: #f8fafc;
      --accent: #10b981;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 100vh;
      padding: 20px;
    }

    header {
      text-align: center;
      margin-bottom: 30px;
    }

    h1 {
      font-size: 2.5rem;
      margin-bottom: 8px;
      color: #60a5fa;
    }

    .stats-bar {
      display: flex;
      gap: 20px;
      background: var(--card-bg);
      padding: 15px 25px;
      border-radius: 12px;
      margin-bottom: 30px;
      border: 1px solid #334155;
    }

    .stat-item {
      font-weight: bold;
      font-size: 1.1rem;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
      width: 100%;
      max-width: 900px;
    }

    .card {
      background: var(--card-bg);
      border: 1px solid #334155;
      border-radius: 16px;
      padding: 20px;
      text-align: center;
      transition: transform 0.2s, border-color 0.2s;
    }

    .card:hover {
      transform: translateY(-4px);
      border-color: var(--primary);
    }

    .card .icon {
      font-size: 3rem;
      margin-bottom: 10px;
    }

    .card h3 {
      margin-bottom: 8px;
    }

    .card p {
      font-size: 0.9rem;
      color: #94a3b8;
      margin-bottom: 15px;
    }

    .btn {
      background: var(--primary);
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 8px;
      font-weight: bold;
      cursor: pointer;
      width: 100%;
      transition: background 0.2s;
    }

    .btn:hover {
      background: var(--primary-dark);
    }

    /* Modal Styling */
    .modal-overlay {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.7);
      justify-content: center;
      align-items: center;
      z-index: 1000;
    }

    .modal {
      background: var(--card-bg);
      padding: 30px;
      border-radius: 16px;
      max-width: 400px;
      width: 90%;
      text-align: center;
      position: relative;
      border: 1px solid #475569;
    }

    .modal h2 {
      margin-bottom: 15px;
    }

    .close-btn {
      position: absolute;
      top: 10px;
      right: 15px;
      background: none;
      border: none;
      color: var(--text);
      font-size: 1.5rem;
      cursor: pointer;
    }

    .answer-input {
      width: 100%;
      padding: 10px;
      margin: 15px 0;
      border-radius: 8px;
      border: 1px solid #475569;
      background: #0f172a;
      color: white;
      text-align: center;
      font-size: 1.2rem;
    }
  </style>
</head>
<body>

  <header>
    <h1>🌎 Malik's Learning World</h1>
    <p>Choose a challenge and test your brain power!</p>
  </header>

  <div class="stats-bar">
    <div class="stat-item">⭐ XP: <span id="xp-count">0</span></div>
    <div class="stat-item">🪙 Coins: <span id="coin-count">0</span></div>
  </div>

  <div class="grid">
    <div class="card">
      <div class="icon">🔢</div>
      <h3>Math Challenge</h3>
      <p>Quick addition and subtraction puzzles!</p>
      <button class="btn" onclick="startMath()">Play Now</button>
    </div>

    <div class="card">
      <div class="icon">📚</div>
      <h3>Word Builder</h3>
      <p>Unscramble words and test your spelling!</p>
      <button class="btn" onclick="startWord()">Play Now</button>
    </div>

    <div class="card">
      <div class="icon">🧠</div>
      <h3>Brain Boost</h3>
      <p>Test logic & pattern recognition!</p>
      <button class="btn" onclick="startBrain()">Play Now</button>
    </div>

    <div class="card">
      <div class="icon">🔬</div>
      <h3>Science Quest</h3>
      <p>Fun space, animal, and nature trivia!</p>
      <button class="btn" onclick="startScience()">Play Now</button>
    </div>
  </div>

  <!-- Game Modal -->
  <div class="modal-overlay" id="gameModal">
    <div class="modal">
      <button class="close-btn" onclick="closeModal()">&times;</button>
      <h2 id="modalTitle">Game Title</h2>
      <p id="modalQuestion">Question goes here</p>
      <input type="text" id="userInput" class="answer-input" placeholder="Type answer..." />
      <button class="btn" onclick="submitAnswer()">Submit</button>
      <p id="feedback" style="margin-top: 10px; font-weight: bold;"></p>
    </div>
  </div>

  <script>
    let xp = 0;
    let coins = 0;
    let currentAnswer = "";

    function updateStats(points) {
      xp += points;
      coins += Math.floor(points / 2);
      document.getElementById('xp-count').innerText = xp;
      document.getElementById('coin-count').innerText = coins;
    }

    function openModal(title, question, answer) {
      document.getElementById('modalTitle').innerText = title;
      document.getElementById('modalQuestion').innerText = question;
      document.getElementById('userInput').value = "";
      document.getElementById('feedback').innerText = "";
      currentAnswer = answer.toString().toLowerCase().trim();
      document.getElementById('gameModal').style.display = 'flex';
    }

    function closeModal() {
      document.getElementById('gameModal').style.display = 'none';
    }

    function submitAnswer() {
      const userVal = document.getElementById('userInput').value.toLowerCase().trim();
      const feedback = document.getElementById('feedback');
      
      if (userVal === currentAnswer) {
        feedback.style.color = "#10b981";
        feedback.innerText = "🎉 Correct! +10 XP";
        updateStats(10);
        setTimeout(closeModal, 1200);
      } else {
        feedback.style.color = "#ef4444";
        feedback.innerText = "❌ Try again!";
      }
    }

    // Mini-Game Generators
    function startMath() {
      const num1 = Math.floor(Math.random() * 10) + 1;
      const num2 = Math.floor(Math.random() * 10) + 1;
      openModal("Math Challenge", `What is ${num1} + ${num2}?`, num1 + num2);
    }

    function startWord() {
      const words = [
        { scrambled: "A-P-P-L-E", answer: "apple" },
        { scrambled: "S-M-A-R-T", answer: "smart" },
        { scrambled: "S-P-A-C-E", answer: "space" }
      ];
      const pick = words[Math.floor(Math.random() * words.length)];
      openModal("Word Builder", `Unscramble: ${pick.scrambled}`, pick.answer);
    }

    function startBrain() {
      openModal("Brain Boost", "Complete the pattern: 2, 4, 6, 8, ?", "10");
    }

    function startScience() {
      openModal("Science Quest", "What planet do we live on?", "earth");
    }
  </script>
</body>
</html>
