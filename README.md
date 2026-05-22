# trushilt<!DOCTYPE html>
<html lang="mn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Tsetsgiin Delguur</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family:Arial, sans-serif;
    }

    body{
      background:#fffafc;
      color:#333;
      line-height:1.6;
    }

    .container{
      width:90%;
      max-width:1200px;
      margin:auto;
    }

    .section{
      padding:80px 0;
    }

    h1,h2,h3{
      margin-bottom:15px;
    }

    .hero{
      background:linear-gradient(rgba(0,0,0,0.4),rgba(0,0,0,0.4)),
      url('https://images.unsplash.com/photo-1525310072745-f49212b5ac6d?q=80&w=1600&auto=format&fit=crop') center/cover;
      height:100vh;
      display:flex;
      align-items:center;
      justify-content:center;
      text-align:center;
      color:white;
    }

    .hero-content{
      max-width:700px;
    }

    .hero h1{
      font-size:4rem;
      margin-bottom:20px;
    }

    .hero p{
      margin-bottom:20px;
      font-size:1.1rem;
    }

    .btn{
      display:inline-block;
      padding:12px 24px;
      border-radius:8px;
      text-decoration:none;
      margin:5px;
      transition:0.3s;
      cursor:pointer;
      border:none;
    }

    .btn-primary{
      background:#ff4f81;
      color:white;
    }

    .btn-primary:hover{
      background:#e63d70;
    }

    .btn-secondary{
      background:white;
      color:#ff4f81;
    }

    .btn-secondary:hover{
      background:#ffe4ec;
    }

    .section-header{
      text-align:center;
      margin-bottom:50px;
    }

    .grid{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:25px;
    }

    .card,
    .feature-card,
    .user-card,
    .admin-card{
      background:white;
      padding:25px;
      border-radius:15px;
      box-shadow:0 5px 15px rgba(0,0,0,0.08);
      transition:0.3s;
    }

    .card:hover,
    .feature-card:hover,
    .user-card:hover,
    .admin-card:hover{
      transform:translateY(-8px);
    }

    .product-image{
      width:100%;
      height:250px;
      object-fit:cover;
      border-radius:10px;
      margin-bottom:15px;
    }

    .price{
      display:block;
      margin-top:10px;
      color:#ff4f81;
      font-weight:bold;
      font-size:1.2rem;
    }

    .search-box{
      text-align:center;
      margin-bottom:40px;
    }

    .search-box input{
      width:300px;
      max-width:100%;
      padding:12px;
      border-radius:8px;
      border:1px solid #ddd;
    }

    .contact-grid{
      display:grid;
      grid-template-columns:1fr 1fr;
      gap:40px;
    }

    .contact-form{
      display:flex;
      flex-direction:column;
    }

    .contact-form input,
    .contact-form textarea{
      padding:12px;
      margin-bottom:15px;
      border:1px solid #ddd;
      border-radius:8px;
    }

    .thank-you{
      color:green;
      margin-top:10px;
    }

    .footer{
      background:#111;
      color:white;
      text-align:center;
      padding:20px;
    }

    .auth-section{
      text-align:center;
      margin-top:30px;
    }

    .order-status{
      background:#fff;
      padding:20px;
      border-radius:12px;
      margin-top:20px;
      box-shadow:0 5px 10px rgba(0,0,0,0.05);
    }

    body.dark{
      background:#111;
      color:white;
    }

    @media(max-width:768px){

      .hero h1{
        font-size:2.5rem;
      }

      .contact-grid{
        grid-template-columns:1fr;
      }
    }

  </style>
</head>

<body>

  <header class="hero">
    <div class="hero-content">
      <p>Тансаг цэцэгний дэлгүүр</p>
      <h1>Таны сайхан мөч бүрт цэцэг</h1>
      <p>Шинэхэн цэцэг, романтик багц, хурдан хүргэлт.</p>

      <a href="#products" class="btn btn-primary">Цэцэг үзэх</a>
      <a href="#contact" class="btn btn-secondary">Холбоо барих</a>
    </div>
  </header>

  <main>

    <section class="section">
      <div class="container">

        <div class="section-header">
          <h2>Цэцэг хайх</h2>
        </div>

        <div class="search-box">
          <input type="text" placeholder="Цэцэг хайх..." />
        </div>

      </div>
    </section>

    <section id="products" class="section">
      <div class="container">

        <div class="section-header">
          <h2>Онцлох багц</h2>
          <p>Тансаг, шинэхэн цэцэгний багцууд</p>
        </div>

        <div class="grid">

          <article class="card">
            <img class="product-image"
            src="https://images.unsplash.com/photo-1519378058457-4c29a0a2efac?q=80&w=1000&auto=format&fit=crop">

            <h3>Розайн романтик</h3>

            <p>Улаан, ягаан роза бүхий романтик багц.</p>

            <span class="price">₮89,000</span>

            <button class="btn btn-primary">
              🛒 Сагсанд нэмэх
            </button>
          </article>

          <article class="card">
            <img class="product-image"
            src="https://images.unsplash.com/photo-1490750967868-88aa4486c946?q=80&w=1000&auto=format&fit=crop">

            <h3>Лилийн багц</h3>

            <p>Тансаг үнэртэй лили цэцгийн багц.</p>

            <span class="price">₮75,000</span>

            <button class="btn btn-primary">
              🛒 Сагсанд нэмэх
            </button>
          </article>

          <article class="card">
            <img class="product-image"
            src="https://images.unsplash.com/photo-1468327768560-75b778cbb551?q=80&w=1000&auto=format&fit=crop">

            <h3>Тюльпан багц</h3>

            <p>Өнгөлөг тюльпан бүхий хайр дүүрэн багц.</p>

            <span class="price">₮65,000</span>

            <button class="btn btn-primary">
              🛒 Сагсанд нэмэх
            </button>
          </article>

        </div>
      </div>
    </section>

    <section class="section">
      <div class="container">

        <div class="section-header">
          <h2>Үйлчилгээ</h2>
        </div>

        <div class="grid">

          <div class="feature-card">
            <h3>🚚 Шууд хүргэлт</h3>
            <p>24 цагийн дотор хүргэлт.</p>
          </div>

          <div class="feature-card">
            <h3>🎁 Захиалгат багц</h3>
            <p>Төрсөн өдөр, хурим, баярт зориулсан.</p>
          </div>

          <div class="feature-card">
            <h3>🌸 Шинэхэн цэцэг</h3>
            <p>Өдөр бүр шинэ тасалсан цэцэг.</p>
          </div>

        </div>
      </div>
    </section>

    <section id="users" class="section">
      <div class="container">

        <div class="section-header">
          <h2>Хэрэглэгчийн хэсэг</h2>
        </div>

        <div class="grid">

          <article class="user-card">
            <h3>📦 Захиалга өгөх</h3>

            <p>Онлайнаар хялбар захиалга.</p>

            <a href="#contact" class="btn btn-primary">
              Захиалах
            </a>
          </article>

          <article class="user-card">
            <h3>💬 Санал хүсэлт</h3>

            <p>Бидэнд хүсэлт, санал илгээнэ үү.</p>

            <a href="#contact" class="btn btn-secondary">
              Илгээх
            </a>
          </article>

          <article class="user-card">
            <h3>📍 Захиалгын төлөв</h3>

            <p>Таны захиалга хүргэлтэнд гарсан.</p>
          </article>

        </div>

        <div class="auth-section">
          <a href="#" class="btn btn-primary">Нэвтрэх</a>
          <a href="#" class="btn btn-secondary">Бүртгүүлэх</a>
        </div>

      </div>
    </section>

    <section class="section">
      <div class="container">

        <div class="section-header">
          <h2>Хэрэглэгчийн сэтгэгдэл</h2>
        </div>

        <div class="grid">

          <article class="card">
            <p>
              "Маш хурдан хүргэлттэй, цэцэг нь гоё байсан."
            </p>

            <h4>- Анужин</h4>
          </article>

          <article class="card">
            <p>
              "Хайртай хүндээ захиалсан багц үнэхээр гоё байсан."
            </p>

            <h4>- Тэмүүлэн</h4>
          </article>

        </div>

      </div>
    </section>

    <section id="admin" class="section">
      <div class="container">

        <div class="section-header">
          <h2>Админ хэсэг</h2>
        </div>

        <div class="grid">

          <article class="admin-card">
            <h3>📋 Захиалгын хяналт</h3>
            <p>Шинэ захиалга удирдах.</p>
          </article>

          <article class="admin-card">
            <h3>🛍️ Бараа бүртгэл</h3>
            <p>Үнэ болон мэдээлэл шинэчлэх.</p>
          </article>

          <article class="admin-card">
            <h3>🚚 Хүргэлтийн удирдлага</h3>
            <p>Хүргэлтийн байршил хянах.</p>
          </article>

        </div>

      </div>
    </section>

    <section id="contact" class="section">
      <div class="container contact-grid">

        <div>
          <h2>Холбоо барих</h2>

          <p>
            Захиалга өгөх бол бидэнд мессеж илгээнэ үү.
          </p>

          <ul>
            <li>Email: info@tsetseg.mn</li>
            <li>Утас: +976 9999-9999</li>
            <li>Хаяг: Улаанбаатар</li>
          </ul>

          <div class="order-status">
            <h3>📦 Захиалгын статус</h3>
            <p>Таны захиалга бэлтгэгдэж байна.</p>
          </div>

        </div>

        <form class="contact-form" onsubmit="showThankYou(event)">

          <label>Таны нэр</label>
          <input type="text" required>

          <label>И-мэйл</label>
          <input type="email" required>

          <label>Мэдээлэл</label>
          <textarea rows="5" required></textarea>

          <button type="submit" class="btn btn-primary">
            Илгээх
          </button>

          <p id="thankYouMessage" class="thank-you" hidden>
            Баярлалаа! Бид таны хүсэлтийг хүлээн авлаа.
          </p>

        </form>

      </div>
    </section>

  </main>

  <footer class="footer">
    <p>© 2026 Tsetsgiin Delguur</p>
  </footer>

  <script>
    function showThankYou(event){
      event.preventDefault();

      document
      .getElementById("thankYouMessage")
      .hidden = false;
    }
  </script>

</body>
</html>
