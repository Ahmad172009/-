# -<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>سنة جديدة سعيدة 2027 ✨🎉</title>
  <style>
    :root {
      --bg1: #090910;
      --bg2: #1c162b;
      --card: rgba(255, 255, 255, 0.08);
      --border: rgba(255, 215, 102, 0.35);
      --text: #fffdf5;
      --gold: #ffd166;
      --gold2: #f59e0b;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 24px;
      font-family: "Tajawal", system-ui, -apple-system, sans-serif;
      color: var(--text);
      background: radial-gradient(circle at top, var(--bg2), var(--bg1));
      overflow: hidden;
      position: relative;
    }

    .spark {
      position: fixed;
      top: -40px;
      animation: fall linear forwards;
      pointer-events: none;
      opacity: 0.92;
    }

    @keyframes fall {
      to {
        transform: translateY(110vh) rotate(360deg);
        opacity: 0;
      }
    }

    .card {
      position: relative;
      z-index: 2;
      width: 100%;
      max-width: 470px;
      padding: 36px 28px;
      border-radius: 28px;
      background: var(--card);
      border: 1px solid var(--border);
      backdrop-filter: blur(16px);
      text-align: center;
      box-shadow: 0 25px 70px rgba(0, 0, 0, 0.6);
    }

    .badge {
      display: inline-block;
      padding: 6px 16px;
      border-radius: 999px;
      background: rgba(255, 209, 102, 0.16);
      border: 1px solid rgba(255, 209, 102, 0.45);
      color: var(--gold);
      font-size: 13px;
      font-weight: 800;
      margin-bottom: 16px;
    }

    h1 {
      font-size: 32px;
      margin-bottom: 10px;
      color: #ffffff;
    }

    .quote {
      min-height: 105px;
      display: grid;
      place-items: center;
      font-size: 19px;
      line-height: 1.85;
      margin: 16px 0 24px;
      padding: 18px;
      border-radius: 18px;
      background: rgba(0, 0, 0, 0.35);
      border: 1px solid rgba(255, 209, 102, 0.2);
    }

    .actions {
      display: flex;
      gap: 12px;
      justify-content: center;
      flex-wrap: wrap;
    }

    button {
      border: 0;
      border-radius: 14px;
      padding: 13px 22px;
      font-size: 15px;
      font-family: inherit;
      cursor: pointer;
      transition: transform 0.15s ease;
    }

    button:hover { transform: translateY(-2px); }

    .primary {
      background: linear-gradient(135deg, var(--gold), var(--gold2));
      color: #140f02;
      font-weight: 800;
      box-shadow: 0 8px 24px rgba(245, 158, 11, 0.35);
    }

    .secondary {
      background: rgba(255, 255, 255, 0.12);
      color: var(--text);
      border: 1px solid rgba(255, 255, 255, 0.22);
    }
  </style>
</head>
<body>
  <main class="card">
    <div class="badge">HAPPY NEW YEAR 2027 🎆</div>
    <h1>كل عام وأنتم بخير ✨</h1>
    <p class="quote" id="quote">سنة جديدة سعيدة على كل الشباب والبنات، الله يجعلها سنة خير وفرح ونجاح للجميع 🎉</p>

    <div class="actions">
      <button class="primary" onclick="nextQuote()">رسالة ثانية ✨</button>
      <button class="secondary" onclick="spawnBurst()">احتفل 🎆</button>
    </div>
  </main>

  <script>
    const quotes = [
      "سنة جديدة سعيدة على كل الشباب والبنات، الله يجعلها سنة خير وفرح ونجاح للجميع 🎉",
      "الله يكتب لكم في 2027 أيام حلوة، ورزق واسع، وضحكة ما تفارق وجوهكم ✨",
      "وداعاً لكل شي تعّبكم، وأهلاً بسنة كلها توفيق وأخبار تسر الخاطر 🎆",
      "لكل شخص غالي في السيرفر: وجودكم خلّى السنة اللي راحت أحلى، وإن شاء الله الجاية أجمل 🥂",
      "يا رب تكون 2027 بداية لكل حلم تنتظرونه، وسنة جبر خواطر للكل 🤍✨"
    ];

    let index = 0;
    function nextQuote() {
      index = (index + 1) % quotes.length;
      document.getElementById("quote").textContent = quotes[index];
      spawnBurst();
    }

    function createSpark() {
      const spark = document.createElement("div");
      spark.className = "spark";
      spark.textContent = ["🎆", "✨", "🎉", "🥂", "⭐"][Math.floor(Math.random() * 5)];
      spark.style.left = Math.random() * 100 + "vw";
      spark.style.fontSize = (16 + Math.random() * 18) + "px";
      spark.style.animationDuration = (4 + Math.random() * 4) + "s";
      document.body.appendChild(spark);
      setTimeout(() => spark.remove(), 8000);
    }

    function spawnBurst() {
      for (let i = 0; i < 10; i++) setTimeout(createSpark, i * 70);
    }

    setInterval(createSpark, 600);
  </script>
</body>
</html>
