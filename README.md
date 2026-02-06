<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Just One Question ❤️</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: black;
      color: white;
      height: 100vh;
    }.page {
  display: none;
  height: 100vh;
  width: 100%;
  justify-content: center;
  align-items: center;
  text-align: center;
  flex-direction: column;
  padding: 30px;
}

.active { display: flex; }

/* MAIN REEL PAGE */
#main {
  background: linear-gradient(180deg, #000000, #1a0000);
}

.heart {
  font-size: 4rem;
  animation: pulse 1.5s infinite;
  margin-bottom: 20px;
}

h1 { font-size: 2.2rem; }

p {
  font-size: 1.2rem;
  line-height: 1.7;
  max-width: 420px;
}

.buttons {
  margin-top: 40px;
  display: flex;
  gap: 20px;
}

button {
  padding: 14px 28px;
  font-size: 1.1rem;
  border-radius: 30px;
  border: none;
  cursor: pointer;
  transition: transform 0.2s;
}

.yes { background: red; color: white; }
.no { background: #222; color: white; }

button:hover { transform: scale(1.05); }

/* YES PAGE */
#yesPage { background: black; }

/* NO PAGE */
#noPage { background: black; }

iframe {
  border-radius: 20px;
  margin-top: 20px;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.2); }
  100% { transform: scale(1); }
}

/* Gift box styles */
.gift {
  margin-top: 30px;
  font-size: 4rem;
  cursor: default;
  transition: transform 0.3s, opacity 0.3s;
  text-align: center;
}
.gift.locked { opacity: 0.7; }
.gift.unlocked { transform: scale(1.1); }
.gift-text { font-size: 1rem; margin-top: 10px; }

.gift-content {
  display: none;
  margin-top: 20px;
}
.rewards {
  display: flex;
  gap: 20px;
  justify-content: center;
  flex-wrap: wrap;
}
.reward {
  background: #111;
  border-radius: 16px;
  padding: 16px;
  width: 160px;
}
.reward img {
  width: 64px;
  height: 64px;
}
  50% { transform: scale(1.2); }
  100% { transform: scale(1); }
}

  </style>
</head>
<body>  <!-- MAIN PAGE -->  <div id="main" class="page active">
    <div class="heart">❤️</div>
    <h1>Luv u coco ❤️</h1>
    <p>
      I don’t need a perfect moment or place.<br /><br />
      I just need you.<br /><br />
      <strong>Will you be mine<br />and my Valentine? 🌹</strong>
    </p><div class="buttons">
  <button class="yes" onclick="yesClicked()">Yes ❤️</button>
  <button class="no" onclick="noClicked(this)">No 😶</button>
</div>

  </div>  <!-- YES PAGE -->  <div id="yesPage" class="page">
    <h1>THANK YOU!!!!! ❤️</h1>
    <p>I choose you. Always. ❤️</p><!-- Gift Box -->
<div id="giftBox" class="gift locked">
  🎁
  <div class="gift-text">Unlocking gift...</div>
</div>

<div id="giftContent" class="gift-content">
  <h2>🎉 Your Gifts 🎉</h2>
  <div class="rewards">
    <div class="reward">
      <img src="https://static.wikia.nocookie.net/gensin-impact/images/5/5a/Item_Primogem.png" alt="Primogems" />
      <p><strong>100,000 Primogems</strong></p>
    </div>
    <div class="reward">
      <img src="https://static.wikia.nocookie.net/gensin-impact/images/4/4a/Item_Intertwined_Fate.png" alt="Intertwined Fate" />
      <p><strong>800 Intertwined Fate</strong></p>
    </div>
  </div>
</div>

  </div>  <!-- NO PAGE -->  <div id="noPage" class="page">
    <h1>🥺</h1><br /><br />
<button onclick="reset()">Try again ❤️</button>

  </div>  <script>
    let noCount = 0;
    const MAX_NO_TRIES = 4;

    function yesClicked() {
      switchPage('yesPage');
      // lock gift then unlock after 5 seconds
      const box = document.getElementById('giftBox');
      const content = document.getElementById('giftContent');
      box.classList.add('locked');
      box.classList.remove('unlocked');
      content.style.display = 'none';
      setTimeout(() => {
        box.classList.remove('locked');
        box.classList.add('unlocked');
        box.innerHTML = '🎁✨<div class="gift-text">Gift Unlocked!</div>';
        content.style.display = 'block';
      }, 5000);
    }

    function noClicked(btn) {
      noCount++;
      if (noCount >= MAX_NO_TRIES) {
        switchPage('noPage');
      } else {
        const x = Math.random() * 200 - 100;
        const y = Math.random() * 200 - 100;
        btn.style.transform = `translate(${x}px, ${y}px)`;
      }
    }

    function switchPage(id) {
      document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
      document.getElementById(id).classList.add('active');
    }

    function reset() {
      noCount = 0;
      // reset button position
      const noBtn = document.querySelector('.no');
      if (noBtn) noBtn.style.transform = 'translate(0,0)';
      switchPage('main');
    }
  </script></body>
</html>
