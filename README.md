# Valentine
Will you be My Valentine?
<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Will You Be My Valentine?</title>
  <style>
    body {
      margin: 0;
      font-family: 'Comic Sans MS', 'Poppins', sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      text-align: center;
    }.card {
  background: white;
  padding: 30px;
  border-radius: 20px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.15);
  max-width: 320px;
  width: 90%;
}

h1 {
  color: #ff4d6d;
}

.buttons {
  margin-top: 25px;
  display: flex;
  justify-content: center;
  gap: 15px;
}

button {
  border: none;
  border-radius: 12px;
  padding: 12px 18px;
  font-size: 18px;
  cursor: pointer;
  transition: all 0.3s ease;
}

#yesBtn {
  background-color: #ff4d6d;
  color: white;
}

#noBtn {
  background-color: #adb5bd;
  color: white;
}

.capoo {
  display: none;
  margin-top: 20px;
}

.capoo img {
  width: 180px;
}

  </style>
</head>
<body>
  <div class="card">
    <h1>Will you be my Valentine? 💖</h1><div class="buttons">
  <button id="yesBtn">Yes 💕</button>
  <button id="noBtn">No 😭</button>
</div>

<div class="capoo" id="capoo">
  <h2>YAYYY!!! 🥰💘</h2>
  <p>You just made me the happiest person 💗</p>
  <img src="https://media.tenor.com/1z9n7c6nBvAAAAAC/bugcat-capoo.gif" alt="Bugcat Capoo celebrating">
</div>

  </div>  <script>
    const yesBtn = document.getElementById('yesBtn');
    const noBtn = document.getElementById('noBtn');
    const capoo = document.getElementById('capoo');

    let yesScale = 1;

    yesBtn.addEventListener('click', () => {
      document.querySelector('.buttons').style.display = 'none';
      capoo.style.display = 'block';
    });

    noBtn.addEventListener('click', () => {
      yesScale += 0.3;
      yesBtn.style.transform = `scale(${yesScale})`;
      noBtn.innerText = 'Are you sure? 😢';
    });
  </script></body>
</html>
