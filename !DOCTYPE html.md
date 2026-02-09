<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
  <title>Be My Valentine?</title>  
  
  <style>  
    body {  
      margin: 0;  
      min-height: 100vh;  
      background: linear-gradient(135deg, #ff758c, #ff7eb3);  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;  
      color: white;  
      text-align: center;  
      padding: 20px;  
    }  
  
    .card {  
      background: rgba(255, 255, 255, 0.18);  
      padding: 32px 24px;  
      border-radius: 24px;  
      width: 100%;  
      max-width: 380px;  
      box-shadow: 0 20px 40px rgba(0,0,0,0.25);  
      backdrop-filter: blur(12px);  
    }  
  
    h1 {  
      font-size: 2em;  
      margin-bottom: 12px;  
    }  
  
    p {  
      font-size: 1.1em;  
      line-height: 1.5;  
      margin-bottom: 28px;  
    }  
  
    .buttons {  
      display: flex;  
      flex-direction: column;  
      gap: 16px;  
    }  
  
    button {  
      padding: 14px;  
      font-size: 1.1em;  
      border-radius: 999px;  
      border: none;  
      cursor: pointer;  
      transition: transform 0.15s ease;  
    }  
  
    button:active {  
      transform: scale(0.96);  
    }  
  
    .yes {  
      background: #ff2f6e;  
      color: white;  
    }  
  
    .no {  
      background: white;  
      color: #ff2f6e;  
    }  
  
    .hidden {  
      display: none;  
    }  
  </style>  
</head>  
<body>  
  
  <div class="card">  
    <h1>Cameron 💖</h1>  
    <p>  
      Every day with you feels like love in its purest form.<br><br>  
      Will you be my Valentine?  
    </p>  
  
    <div class="buttons" id="buttons">  
      <button class="yes" onclick="sayYes()">Yes 💕</button>  
      <button class="no" onclick="sayNo()">No 🙈</button>  
    </div>  
  
    <div id="message" class="hidden">  
      <h1>YAY!! 🥰</h1>  
      <p>  
        I’m so lucky to love you.<br>  
        Happy Valentine’s Day, my forever ❤️  
      </p>  
    </div>  
  </div>  
  
  <script>  
    function sayYes() {  
      document.getElementById("buttons").classList.add("hidden");  
      document.getElementById("message").classList.remove("hidden");  
    }  
  
    function sayNo() {  
      alert("Nice try 😘 That button is just for decoration.");  
    }  
  </script>  
  
</body>  
</html>  
