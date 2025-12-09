<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>متجر العالم - Abdulrahman Hussein</title>
  <meta name="description" content="متجر العالم - متجرك لبيع كل شيء على الإنترنت">
  <style>
    :root{--accent:#0b75c9;--bg:#f7f9fc;--card:#ffffff}
    *{box-sizing:border-box}
    body{font-family: "Segoe UI", Tahoma, Arial, sans-serif;background:var(--bg);color:#111;margin:0;padding:0}
    header{background:linear-gradient(90deg,var(--accent),#0f9bd6);color:#fff;padding:18px 20px}
    .container{max-width:1100px;margin:20px auto;padding:0 16px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:56px;height:56px;border-radius:10px;background:#fff;color:var(--accent);display:flex;align-items:center;justify-content:center;font-weight:700}
    .search-bar{margin-top:12px;display:flex;gap:8px}
    .search-bar input{flex:1;padding:10px;border-radius:8px;border:none}
    .search-bar button{background:#fff;border:none;padding:10px 14px;border-radius:8px;cursor:pointer}

    nav{display:flex;gap:12px;margin-top:12px}
    nav a{color:#e6f6ff;text-decoration:none;font-weight:600}

    .hero{display:flex;align-items:center;justify-content:space-between;gap:20px;padding:22px 0}
    .hero h1{margin:0;font-size:28px}
    .hero p{margin:6px 0 0;color:#e7f7ff}

    .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:16px;margin-top:18px}
    .card{background:var(--card);padding:12px;border-radius:10px;box-shadow:0 6px 18px rgba(12,20,40,0.06);display:flex;flex-direction:column;gap:8px}
    .card img{width:100%;height:150px;object-fit:cover;border-radius:8px}
    .card h3{margin:0;font-size:16px}
    .price{font-weight:700}
    .actions{display:flex;gap:8px;margin-top:auto}
    .btn{padding:8px 10px;border-radius:8px;border:none;cursor:pointer}
    .btn-primary{background:var(--accent);color:#fff}
    .btn-outline{background:transparent;border:1px solid #ddd}

    footer{margin-top:28px;padding:18px 0;color:#333;text-align:center}

    @media (max-width:600px){.hero{flex-direction:column;align-items:flex-start}.logo{width:48px;height:48px}}
  </style>
</head>
<body>
  <header>
    <div class="container">
      <div class="brand">
        <div class="logo">ع</div>
        <div>
          <div style="font-weight:800;font-size:20px">متجر العالم</div>
          <div style="font-size:13px;opacity:.9">لصاحب المتجر: عبد الرحمن حسين</div>
        </div>
      </div>

      <div class="search-bar">
        <input type="search" id="searchInput" placeholder="ابحث عن منتج...">
        <button onclick="searchProducts()">بحث</button>
      </div>

      <nav>
        <a href="#">الرئيسية</a>
        <a href="#products">المنتجات</a>
        <a href="#about">من نحن</a>
        <a href="#contact">اتصل بنا</a>
      </nav>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <div>
        <h1>أهلاً بك في متجر العالم</h1>
        <p>اشترِ، بيع، واستكشف آلاف المنتجات من كل أنحاء العالم — تجربة بسيطة وآمنة.</p>
      </div>
      <div>
        <button class="btn btn-primary" onclick="openCart()">سلة التسوق (0)</button>
      </div>
    </section>

    <section id="products">
      <h2>منتجات مختارة</h2>
      <div class="grid" id="productGrid"></div>
    </section>

    <section id="about" style="margin-top:20px">
      <h2>من نحن</h2>
      <p>متجر العالم تأسس ليقدّم لك أفضل تجربة تسوّق إلكتروني. المالك: عبد الرحمن حسين.</p>
    </section>

    <section id="contact" style="margin-top:12px">
      <h2>اتصل بنا</h2>
      <p>البريد الإلكتروني: <strong>abdulrahman@example.com</strong></p>
    </section>

    <footer>
      <small>© <span id="year"></span> متجر العالم — جميع الحقوق محفوظة — صاحب المتجر: عبد الرحمن حسين</small>
    </footer>
  </main>

  <script>
    const products = [
      {id:1,title:'هاتف ذكي',price:'12,500 ETB',img:'https://picsum.photos/seed/p1/400/300'},
      {id:2,title:'حذاء رياضي',price:'3,200 ETB',img:'https://picsum.photos/seed/p2/400/300'},
      {id:3,title:'ساعة يد',price:'1,800 ETB',img:'https://picsum.photos/seed/p3/400/300'},
      {id:4,title:'حقيبة ظهر',price:'950 ETB',img:'https://picsum.photos/seed/p4/400/300'},
      {id:5,title:'سماعات',price:'650 ETB',img:'https://picsum.photos/seed/p5/400/300'},
      {id:6,title:'كاميرا صغيرة',price:'7,900 ETB',img:'https://picsum.photos/seed/p6/400/300'}
    ];

    function renderProducts(list){
      const grid = document.getElementById('productGrid');
      grid.innerHTML = '';
      list.forEach(p=>{
        const card = document.createElement('div'); card.className='card';
        card.innerHTML = `
          <img src="${p.img}" alt="${p.title}">
          <h3>${p.title}</h3>
          <div class="price">${p.price}</div>
          <div class="actions">
            <button class="btn btn-primary" onclick="addToCart(${p.id})">أضف للسلة</button>
            <button class="btn btn-outline" onclick="viewProduct(${p.id})">عرض</button>
          </div>`;
        grid.appendChild(card);
      })
    }

    function searchProducts(){
      const q = document.getElementById('searchInput').value.trim();
      if(!q){renderProducts(products);return}
      const filtered = products.filter(p=>p.title.includes(q) || p.price.includes(q));
      renderProducts(filtered);
    }

    function addToCart(id){
      alert('تمت إضافة المنتج إلى السلة (اختباري). ID: '+id);
    }
    function viewProduct(id){
      const p = products.find(x=>x.id===id);
      alert('عرض المنتج: '+p.title+' — '+p.price);
    }
    function openCart(){
      alert('سلة التسوق (وظيفة اختبارية)');
    }

    document.getElementById('year').textContent = new Date().getFullYear();
    renderProducts(products);
  </script>
</body>
</html>
