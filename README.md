<html lang="en">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Login | Kantamxs</title>
  <style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Comic Sans MS', cursive, sans-serif;
    background: url('https://i.postimg.cc/ZKppQytj/20250806-180912.jpg') no-repeat center center fixed;
    background-size: cover;
    height: 100vh;
    display: flex;
    justify-content: center; /* จัดกลางแนวนอน */
    align-items: center;     /* จัดกลางแนวตั้ง */
  }

  .center-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    width: 100%;
    max-width: 500px;
  }

  .login-box {
    background: rgba(255, 240, 245, 0.6);
    backdrop-filter: blur(8px);
    -webkit-backdrop-filter: blur(8px);
    padding: 30px;
    border-radius: 20px;
    text-align: center;
    width: 100%;
    box-shadow: 0 0 20px rgba(0,0,0,0.1);
    transition: transform 0.8s ease, opacity 0.8s ease;
  }

  h2 {
    color: #ff69b4;
    margin-bottom: 20px;
  }

  input[type="text"],
  input[type="password"] {
    padding: 17px;
    margin: 15px 0;
    width: 100%;
    border: 2px solid #ffb6c1;
    border-radius: 10px;
    font-size: 16px;
    outline: none;
  }

  button {
    padding: 15px 25px;
    background-color: #ff69b4;
    color: white;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    font-size: 16px;
  }

  /* กล่องล็อกอินเลื่อนออก */
  .login-box.slide-out {
    transform: translateX(-150%);
    opacity: 0;
  }

  /* กล่องรูปภาพตอนซ่อน */
  #imageContainer {
    display: none;
    opacity: 0;
    transform: translateX(150%);
    transition: transform 0.8s ease, opacity 0.8s ease;
  }

  /* กล่องรูปภาพเลื่อนเข้า */
  #imageContainer.show {
    opacity: 1;
    transform: translateX(0);
  }

  .hidden { display: none; }

  .image-container img {
    max-width: 100%;
    border-radius: 15px;
    margin-top: 20px;
    box-shadow: 0 0 15px rgba(0,0,0,0.2);
  }

  /* กล่องแจ้งเตือน */
  #errorBox {
    position: fixed;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    background: white;
    padding: 20px 30px;
    border-radius: 15px;
    box-shadow: 0 0 20px rgba(0,0,0,0.3);
    text-align: center;
    z-index: 9999;
  }

  #errorBox p {
    margin-bottom: 15px;
    color: #ff69b4;
    font-weight: bold;
  }

  #errorBox button {
    padding: 10px 20px;
    background: #ff69b4;
    color: white;
    border: none;
    border-radius: 10px;
    cursor: pointer;
  }
  
   #bottomRightBox {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: rgba(255, 182, 193, 0.9);
    color: white;
    padding: 15px 20px;
    border-radius: 12px;
    font-weight: bold;
    font-size: 13px;
    opacity: 1;
    transition: opacity 0.8s ease; /* กำหนดเวลา fade */
    z-index: 10000;
}

.hidden-bottom { 
    opacity: 0;           /* ค่อย ๆ จาง */
    pointer-events: none; /* ไม่สามารถคลิก */
}

</style>
 </head>
 <body id="pageBody">
  <div class="center-container" id="loginContainer">
  <!-- กล่องล็อกอิน -->
  <div class="login-box" id="loginForm">
    <h2>Hello everyone who entered. 💖</h2>
    <input type="text" id="username" placeholder="Username na hubb">
    <input type="password" id="password" placeholder="Password (dd,mm)">
    <button type="button" onclick="login()">Login</button>
  </div>
</div>

<div class="center-container" id="imageContainer">
  <!-- กล่องแสดงรูป -->
  <div class="login-box" id="imageBox">
    <h2>Hi na hub you!! 🌸</h2>
    <div class="image-container">
      <img src="https://i.postimg.cc/FHhLwWpG/how-You-20250914-233456-0000.png" alt="My Image">
    </div>
  </div>
</div>

  <!-- กล่องข้อความมุมขวาล่าง -->
  <div id="bottomRightBox">ดีฮ่ะ สำหรับคนที่เข้ามาลองดูก็นี่ฮับ Username **korawit** Password **0301** ถ้าใส่ของตัวเองก็น่าจะไม่ได้น่ะ💖</div>

  <!-- กล่องแจ้งเตือน -->
  <div id="errorBox" class="hidden">
    <p>❌ Username หรือ Password ไม่ถูกต้อง</p>
    <button onclick="closeError()">ตกลง</button>
  </div>
  <script>
  // รายชื่อผู้ใช้ พร้อมกำหนดภาพพื้นหลังและภาพแสดงผลเฉพาะของแต่ละคน
  const users = [
    {
      username: 'korawit',
      password: '0301',
      background: 'https://i.postimg.cc/ZR3vQCC6/8b57589a-f721-4045-a41f-cdce91ef30e5.jpg',
      image: 'https://i.postimg.cc/FHhLwWpG/how-You-20250914-233456-0000.png',
      greeting: 'Hi na hub you!! 🌸'
    },
    {
      username: 'kantamxs',
      password: '2606',
      background: 'https://i.postimg.cc/7Pjzx1M8/1-Clearnote.jpg',  // ใส่ลิงก์ภาพพื้นหลังของ kantamxs
      image: 'https://i.postimg.cc/1tRJJw5X/20250915-031854-0000.png',
      greeting: 'Hi na hub JuneNae~ Kantamxs! 🌸'
    }
    // เพิ่มผู้ใช้เพิ่มเติมได้ในรูปแบบเดียวกัน
  ];

  function login() {
  const usernameInput = document.getElementById('username').value.trim();
  const passwordInput = document.getElementById('password').value.trim();

  const user = users.find(u =>
    u.username.toLowerCase() === usernameInput.toLowerCase() &&
    u.password === passwordInput
  );

  if (user) {
    const loginContainer = document.getElementById('loginContainer');
    
    loginContainer.style.transform = "translateX(-150%)";
    loginContainer.style.opacity = "0";

    // fade-out bottom box
    const bottomBox = document.getElementById('bottomRightBox');
    bottomBox.classList.add('hidden-bottom');
    setTimeout(() => {
    loginContainer.style.display = 'none';
    bottomBox.style.display = 'none';

    const imageContainer = document.getElementById('imageContainer');
    imageContainer.style.display = 'flex';
    setTimeout(() => imageContainer.classList.add('show'), 50);

    const body = document.getElementById('pageBody');
    body.style.backgroundImage = `url('${user.background}')`;
    body.style.backgroundRepeat = "no-repeat";
    body.style.backgroundSize = "cover";
    body.style.backgroundPosition = "center";

    const imageBox = document.getElementById('imageBox');
    imageBox.querySelector('h2').textContent = user.greeting;
    imageBox.querySelector('img').src = user.image;
}, 800);

  } else {
  document.getElementById('errorBox').classList.remove('hidden');
}
  }

    function closeError() {
    document.getElementById('errorBox').classList.add('hidden');
  }

  // ฟังเหตุการณ์กด Enter บนช่อง input
  const usernameInput = document.getElementById('username');
  const passwordInput = document.getElementById('password');

  usernameInput.addEventListener('keydown', function(event) {
    if (event.key === 'Enter') {  // ถ้ากด Enter
      login();
    }
  });

  passwordInput.addEventListener('keydown', function(event) {
    if (event.key === 'Enter') {
      login();
    }
  });
 </script>
</body>
</html>
