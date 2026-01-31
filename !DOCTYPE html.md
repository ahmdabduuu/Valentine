#   
  
  
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8" />  
<meta name="viewport" content="width=device-width, initial-scale=1.0" />  
<title>Valentine</title>  
  
<style>  
  body {  
    margin: 0;  
    height: 100vh;  
    background: #f6dce4;  
    display: flex;  
    align-items: center;  
    justify-content: center;  
    font-family: Arial, sans-serif;  
  }  
  
  /* Desktop block */  
  .desktop-warning {  
    display: none;  
    font-size: 18px;  
    text-align: center;  
    padding: 30px;  
  }  
  
  /* Card */  
  .card {  
    background: #fff;  
    width: 90%;  
    max-width: 360px;  
    height: 320px;  
    border-radius: 18px;  
    text-align: center;  
    padding: 30px 20px;  
    position: relative;  
  }  
  
  .bear {  
    width: 80px;  
    height: 80px;  
    background: #f2b179;  
    border-radius: 50%;  
    margin: 0 auto 20px;  
    position: relative;  
  }  
  
  .bear::before,  
  .bear::after {  
    content: "";  
    width: 18px;  
    height: 18px;  
    background: #f2b179;  
    position: absolute;  
    top: -6px;  
    border-radius: 50%;  
  }  
  
  .bear::before { left: 8px; }  
  .bear::after { right: 8px; }  
  
  .heart {  
    position: absolute;  
    top: -10px;  
    right: -10px;  
    font-size: 22px;  
  }  
  
  h2 {  
    font-weight: 600;  
    font-size: 18px;  
    margin-bottom: 40px;  
  }  
  
  .buttons {  
    position: relative;  
    height: 80px;  
  }  
  
  button {  
    border: none;  
    padding: 12px 26px;  
    border-radius: 22px;  
    font-size: 16px;  
    position: absolute;  
  }  
  
  .yes {  
    background: #ff4f7a;  
    color: white;  
    left: 60px;  
  }  
  
  .no {  
    background: #eee;  
    color: #333;  
    left: 180px;  
  }  
  
  .note {  
    margin-top: 60px;  
    font-size: 12px;  
    color: #777;  
  }  
  
  /* Desktop detection */  
  @media (hover: hover) and (pointer: fine) {  
    .card {  
      display: none;  
    }  
    .desktop-warning {  
      display: block;  
    }  
  }  
</style>  
</head>  
  
<body>  
  
<div class="desktop-warning">  
  📱 Please open this page on a mobile phone  
</div>  
  
<div class="card">  
  <div class="bear">  
    <div class="heart">❤️</div>  
  </div>  
  
  <h2>nirali will you be my valentine?</h2>  
  
  <div class="buttons">  
    <button class="yes" onclick="alert('💖 Yay! 💖')">Yes</button>  
    <button class="no" id="noBtn">No</button>  
  </div>  
  
  <div class="note">*“No” seems a bit shy 😈</div>  
</div>  
  
<script>  
  const noBtn = document.getElementById("noBtn");  
  const card = document.querySelector(".card");  
  
  function moveButton() {  
    const maxX = card.clientWidth - noBtn.clientWidth;  
    const maxY = card.clientHeight - noBtn.clientHeight - 120;  
  
    const x = Math.random() * maxX;  
    const y = Math.random() * maxY + 120;  
  
    noBtn.style.left = x + "px";  
    noBtn.style.top = y + "px";  
  }  
  
  // Mobile touch only  
  noBtn.addEventListener("touchstart", moveButton);  
</script>  
  
</body>  
</html>  
