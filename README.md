<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>البرعي | الحياة طريقان لا ثالث لهما – كتاب جديد روحاني</title>

  <!-- Fonts & Icons -->
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;800;900&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

  <style>
    :root {
      --primary-color: #1a5f7a;
      --secondary-color: #159895;
      --accent-color: #57c5b6;
      --gold-color: #d4af37;
      --dark-bg: #0f172a;
      --light-bg: #f8fafc;
      --text-dark: #1e293b;
      --text-light: #64748b;
    }
    *{margin:0;padding:0;box-sizing:border-box;font-family:'Tajawal',sans-serif}
    body{background:linear-gradient(135deg,#0f172a 0%,#1e293b 100%);color:#fff;line-height:1.8;overflow-x:hidden}
    a{text-decoration:none;color:inherit}
    nav{position:fixed;top:0;width:100%;padding:20px 50px;background:rgba(15,23,42,.95);backdrop-filter:blur(10px);z-index:1000;border-bottom:1px solid rgba(212,175,55,.2);transition:all .3s ease}
    nav.scrolled{padding:15px 50px;background:rgba(15,23,42,.98);box-shadow:0 5px 30px rgba(0,0,0,.3)}
    .nav-container{max-width:1400px;margin:0 auto;display:flex;justify-content:space-between;align-items:center}
    .logo{font-size:2rem;font-weight:800;color:var(--gold-color);display:flex;align-items:center;gap:10px;text-shadow:2px 2px 4px rgba(0,0,0,.3)}
    .logo i{font-size:1.7rem}
    .nav-links{display:flex;gap:40px;list-style:none}
    .nav-links a{position:relative;font-weight:500;font-size:1.1rem;transition:color .3s}
    .nav-links a::after{content:'';position:absolute;bottom:-5px;right:0;width:0;height:2px;background:var(--gold-color);transition:width .3s}
    .nav-links a:hover{color:var(--gold-color)}
    .nav-links a:hover::after{width:100%}
    .hero{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:120px 50px 50px;position:relative;overflow:hidden}
    .hero::before{content:'';position:absolute;inset:0;background:radial-gradient(circle at 20% 50%,rgba(21,152,149,.15) 0%,transparent 50%),radial-gradient(circle at 80% 80%,rgba(212,175,55,.1) 0%,transparent 50%);pointer-events:none}
    .hero-container{max-width:1400px;width:100%;display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;position:relative;z-index:1}
    .hero-content{animation:fadeInRight 1s ease}
    .hero-badge{display:inline-block;padding:10px 25px;background:rgba(212,175,55,.15);border:1px solid var(--gold-color);border-radius:50px;color:var(--gold-color);font-weight:600;margin-bottom:25px;font-size:.95rem;letter-spacing:1px}
    .hero h1{font-size:4rem;font-weight:900;line-height:1.2;margin-bottom:20px;background:linear-gradient(135deg,#fff 0%,var(--accent-color) 100%);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
    .hero-subtitle{font-size:1.8rem;color:var(--gold-color);margin-bottom:25px;font-weight:700}
    .hero-description{font-size:1.2rem;color:#cbd5e1;margin-bottom:40px;line-height:2;max-width:600px}
    .hero-buttons{display:flex;gap:20px;flex-wrap:wrap}
    .btn-primary{padding:18px 40px;background:linear-gradient(135deg,var(--primary-color) 0%,var(--secondary-color) 100%);color:#fff;border-radius:50px;font-weight:700;font-size:1.1rem;display:inline-flex;align-items:center;gap:10px;transition:all .3s ease;box-shadow:0 10px 30px rgba(21,152,149,.3)}
    .btn-primary:hover{transform:translateY(-3px);box-shadow:0 15px 40px rgba(21,152,149,.4)}
    .btn-secondary{padding:18px 40px;background:transparent;color:#fff;border-radius:50px;font-weight:700;font-size:1.1rem;display:inline-flex;align-items:center;gap:10px;border:2px solid var(--gold-color);transition:all .3s ease}
    .btn-secondary:hover{background:var(--gold-color);color:var(--dark-bg);transform:translateY(-3px)}
    .hero-image{animation:fadeInLeft 1s ease;display:flex;justify-content:center}
    .book-showcase{position:relative;width:400px;height:550px;perspective:1000px}
    .book-cover{width:100%;height:100%;border-radius:15px;box-shadow:0 30px 60px rgba(0,0,0,.4),0 0 0 1px rgba(255,255,255,.1);object-fit:cover;transform:rotateY(-15deg) rotateX(5deg);transition:transform .5s}
    .book-showcase:hover .book-cover{transform:rotateY(-5deg) rotateX(2deg) scale(1.02)}
    .floating-elements{position:absolute;inset:0;pointer-events:none}
    .float-1{position:absolute;top:-30px;right:-30px;width:80px;height:80px;background:var(--gold-color);border-radius:50%;opacity:.2;animation:float 6s ease-in-out infinite}
    .float-2{position:absolute;bottom:-20px;left:-20px;width:120px;height:120px;border:3px solid var(--secondary-color);border-radius:50%;opacity:.3;animation:float 8s ease-in-out infinite reverse}
    .about-book{padding:100px 50px;background:linear-gradient(180deg,rgba(15,23,42,1) 0%,rgba(30,41,59,1) 100%);position:relative}
    .section-container{max-width:1200px;margin:auto}
    .section-header{text-align:center;margin-bottom:60px}
    .section-header h2{font-size:2.8rem;color:var(--gold-color);margin-bottom:15px;position:relative;display:inline-block}
    .section-header h2::after{content:'';position:absolute;bottom:-10px;left:50%;transform:translateX(-50%);width:80px;height:4px;background:linear-gradient(90deg,var(--primary-color),var(--secondary-color));border-radius:2px}
    .section-header p{color:var(--text-light);font-size:1.2rem;margin-top:25px}
    .book-details{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:40px;margin-top:50px}
    .detail-card{background:rgba(255,255,255,.03);border:1px solid rgba(255,255,255,.1);border-radius:20px;padding:40px;text-align:center;transition:all .3s ease;backdrop-filter:blur(10px)}
    .detail-card:hover{transform:translateY(-10px);border-color:var(--gold-color);box-shadow:0 20px 40px rgba(0,0,0,.2)}
    .detail-icon{width:70px;height:70px;background:linear-gradient(135deg,var(--primary-color),var(--secondary-color));border-radius:50%;display:flex;align-items:center;justify-content:center;margin:0 auto 25px;font-size:1.8rem;color:#fff}
    .detail-card h3{font-size:1.5rem;margin-bottom:15px;color:#fff}
    .detail-card p{color:var(--text-light);line-height:1.8}
    .author-section{padding:100px 50px;background:var(--dark-bg);position:relative;overflow:hidden}
    .author-section::before{content:'';position:absolute;inset:0;background:url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='%23159895' fill-opacity='.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");opacity:.5}
    .author-container{max-width:1000px;margin:auto;display:grid;grid-template-columns:300px 1fr;gap:60px;align-items:center;position:relative;z-index:1}
    .author-image{width:300px;height:300px;border-radius:50%;background:linear-gradient(135deg,var(--primary-color),var(--secondary-color));display:flex;align-items:center;justify-content:center;font-size:6rem;color:#fff;box-shadow:0 20px 50px rgba(0,0,0,.3);border:5px solid var(--gold-color)}
    .author-info h3{font-size:2.2rem;color:var(--gold-color);margin-bottom:10px}
    .author-info .author-title{color:var(--accent-color);font-size:1.2rem;margin-bottom:25px;font-weight:600}
    .author-info p{color:#cbd5e1;line-height:2;font-size:1.1rem}
    .download-section{padding:100px 50px;background:linear-gradient(135deg,rgba(21,152,149,.1) 0%,rgba(26,95,122,.1) 100%);text-align:center;position:relative}
    .download-section::before{content:'';position:absolute;inset:0;background:radial-gradient(circle at center,rgba(212,175,55,.1) 0%,transparent 70%)}
    .download-container{max-width:800px;margin:auto;position:relative;z-index:1}
    .download-box{background:rgba(255,255,255,.05);border:2px solid rgba(212,175,55,.3);border-radius:30px;padding:60px;backdrop-filter:blur(10px);margin-top:50px}
    .file-info{display:flex;justify-content:center;gap:40px;margin:30px 0;flex-wrap:wrap}
    .file-stat{display:flex;align-items:center;gap:10px;color:var(--text-light);font-size:1.1rem}
    .file-stat i{color:var(--gold-color);font-size:1.3rem}
    .download-btn{display:inline-flex;align-items:center;gap:15px;padding:25px 60px;background:linear-gradient(135deg,var(--gold-color) 0%,#b8941f 100%);color:var(--dark-bg);border-radius:50px;font-weight:800;font-size:1.3rem;margin-top:30px;transition:all .3s ease;box-shadow:0 15px 40px rgba(212,175,55,.3)}
    .download-btn:hover{transform:translateY(-5px) scale(1.02);box-shadow:0 20px 50px rgba(212,175,55,.4)}
    footer{padding:50px;text-align:center;border-top:1px solid rgba(255,255,255,.1);background:var(--dark-bg)}
    .footer-content{max-width:1200px;margin:auto}
    .footer-logo{font-size:2rem;font-weight:800;color:var(--gold-color);margin-bottom:20px}
    .footer-text{color:var(--text-light);margin-bottom:30px;font-size:1.1rem}
    .social-links{display:flex;justify-content:center;gap:20px;margin-bottom:30px}
    .social-links a{width:50px;height:50px;background:rgba(255,255,255,.05);border-radius:50%;display:flex;align-items:center;justify-content:center;color:#fff;font-size:1.3rem;transition:all .3s ease;border:1px solid rgba(255,255,255,.1)}
    .social-links a:hover{background:var(--primary-color);transform:translateY(-5px);border-color:var(--primary-color)}
    .copyright{color:var(--text-light);font-size:.95rem;padding-top:30px;border-top:1px solid rgba(255,255,255,.05)}
    @keyframes fadeInRight{from{opacity:0;transform:translateX(50px)}to{opacity:1;transform:translateX(0)}}
    @keyframes fadeInLeft{from{opacity:0;transform:translateX(-50px)}to{opacity:1;transform:translateX(0)}}
    @keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-20px)}}
    @media (max-width:992px){
      .hero-container{grid-template-columns:1fr;text-align:center}
      .hero-content{order:2}.hero-image{order:1}
      .hero h1{font-size:2.8rem}
      .book-showcase{width:300px;height:420px}
      .author-container{grid-template-columns:1fr;text-align:center}
    }
    @media (max-width:576px){
      .hero h1{font-size:2.2rem}
      .hero-buttons{justify-content:center}
      .download-box{padding:40px 20px}
    }
  </style>
</head>
<body>

<!-- ========== Navigation ========== -->
<nav id="navbar">
  <div class="nav-container">
    <a href="#" class="logo">
      <i class="fas fa-book-open"></i>   <!-- أيقونة الكتاب المفتوح -->
      البرعي
    </a>
    <ul class="nav-links">
      <li><a href="#home">الرئيسية</a></li>
      <li><a href="#about">عن الكتاب</a></li>
      <li><a href="#author">المؤلف</a></li>
      <li><a href="#download">تحميل</a></li>
    </ul>
  </div>
</nav>

<!-- ================= Hero Section ================= -->
<section class="hero" id="home">
  <div class="hero-container">
    <div class="hero-content">
      <span class="hero-badge">كتاب روحاني جديد</span>
      <h1>الحياة طريقان لا ثالث لهما</h1>
      <!-- الشعار الجديد تحت العنوان -->
      <h2 class="hero-subtitle">كتاب جديد روحاني</h2>

      <p class="hero-description">
        رحلة روحانية عميقة تجمع بين أصالة التراث الإسلامي ومعاصرة الفهم الروحي،
        تناقش علاقة العبد بربه وكيفية السير على الصراط المستقيم في زمن الفتن والشبهات.
      </p>

      <div class="hero-buttons">
        <a href="#download" class="btn-primary">
          <i class="fas fa-download"></i> تحميل الكتاب الآن
        </a>
        <a href="#about" class="btn-secondary">
          <i class="fas fa-info-circle"></i> اكتشف المزيد
        </a>
      </div>
    </div>

    <div class="hero-image">
      <div class="book-showcase">
        <div class="floating-elements">
          <div class="float-1"></div>
          <div class="float-2"></div>
        </div>
        <!-- صورة الغلاف -->
        <img src="https://i.postimg.cc/0y07cYbr/alhyat-tryqan-la-thalth-lhma-20251107-080051-0000.png" alt="غلاف الكتاب" class="book-cover">
      </div>
    </div>
  </div>
</section>

<!-- ================= About Book ================= -->
<section class="about-book" id="about">
  <div class="section-container">
    <div class="section-header scroll-reveal">
      <h2>عن الكتاب</h2>
      <p>محتوى ثري يجمع بين العلم الشرعي والتزكية الروحانية</p>
    </div>

    <div class="book-details">
      <div class="detail-card scroll-reveal">
        <div class="detail-icon"><i class="fas fa-mosque"></i></div>
        <h3>محتوى ديني أصيل</h3>
        <p>يستند الكتاب إلى النصوص الشرعية الأصيلة مع فهم عميق للسياقات الروحانية والتربوية</p>
      </div>
      <div class="detail-card scroll-reveal">
        <div class="detail-icon"><i class="fas fa-heart"></i></div>
        <h3>تزكية وإحسان</h3>
        <p>يركز على تزكية النفس وتهذيب السلوك وتحقيق الإحسان في العبادة والمعاملة</p>
      </div>
      <div class="detail-card scroll-reveal">
        <div class="detail-icon"><i class="fas fa-road"></i></div>
        <h3>طريق الاستقامة</h3>
        <p>يوضح معالم الطريق الصحيح ويبين الفرق بين دروب الهداية ومسالك الضلال</p>
      </div>
      <div class="detail-card scroll-reveal">
        <div class="detail-icon"><i class="fas fa-lightbulb"></i></div>
        <h3>نور المعرفة</h3>
        <p>يقدم رؤية واضحة لعلاقة العبد بربه وكيفية تحقيق العبودية الحقة</p>
      </div>
    </div>
  </div>
</section>

<!-- ================= Author ================= -->
<section class="author-section" id="author">
  <div class="author-container">
    <div class="author-image scroll-reveal">
      <i class="fas fa-user"></i>
    </div>
    <div class="author-info scroll-reveal">
      <h3>عبد الرحيم محمد عبدالرحمن أحمد</h3>
      <div class="author-title">المؤلف والباحث في العلوم الإسلامية</div>
      <p>
        كاتف وباحث متخصص في العلوم الشرعية والتصوف الإسلامي الأصيل. يتميز بأسلوبه السلس العميق في تناول القضايا الروحانية والتربوية،
        مع التركيز على الجمع بين الأصالة والمعاصرة في العرض. يهدف من خلال كتاباته إلى إحياء القيم الروحانية والأخلاقية في المجتمع المسلم،
        وتقديم رؤية إسلامية متكاملة للحياة.
      </p>
    </div>
  </div>
</section>

<!-- ================= Download ================= -->
<section class="download-section" id="download">
  <div class="download-container">
    <div class="section-header scroll-reveal">
      <h2>تحميل الكتاب</h2>
      <p>احصل على نسختك الإلكترونية مجاناً</p>
    </div>

    <div class="download-box scroll-reveal">
      <div class="file-info">
        <div class="file-stat"><i class="fas fa-file-pdf"></i><span>صيغة PDF</span></div>
        <div class="file-stat"><i class="fas fa-book"></i><span>عدد الصفحات 54</span></div>
        <div class="file-stat"><i class="fas fa-weight-hanging"></i><span>حجم الملف 1.68 ميجا</span></div>
      </div>
      <p style="color:#cbd5e1;margin:20px 0;line-height:1.8">
        يمكنك تحميل الكتاب بصيغة PDF عالية الجودة للقراءة على جميع الأجهزة
      </p>
      <!-- رابط التحميل المباشر -->
      <a href="https://1drv.ms/b/s!AvoPWMdhSLKall0i-5oP8ZUpKYTU" class="download-btn" download>
        <i class="fas fa-cloud-download-alt"></i> تحميل الكتاب
      </a>
    </div>
  </div>
</section>

<!-- ================= Footer ================= -->
<footer>
  <div class="footer-content">
    <div class="footer-logo"><i class="fas fa-book-open"></i> البرعي</div>
    <p class="footer-text">منصة خاصة بنشر الكتب الروحانية والإسلامية الأصيلة</p>
    <div class="social-links">
      <a href="#"><i class="fab fa-twitter"></i></a>
      <a href="#"><i class="fab fa-facebook-f"></i></a>
      <a href="#"><i class="fab fa-instagram"></i></a>
      <a href="#"><i class="fab fa-telegram-plane"></i></a>
    </div>
    <div class="copyright">جميع الحقوق محفوظة &copy; 2025 البرعي</div>
  </div>
</footer>

<script>
  // navbar shadow
  window.addEventListener('scroll',()=>{
    document.getElementById('navbar').classList.toggle('scrolled',window.scrollY>50);
  });
  // smooth scroll
  document.querySelectorAll('a[href^="#"]').forEach(a=>{
    a.addEventListener('click',e=>{
      e.preventDefault();
      document.querySelector(a.getAttribute('href')).scrollIntoView({behavior:'smooth'})
    })
  });
  // scroll reveal
  const obs=new IntersectionObserver((en)=>en.forEach(e=>e.isIntersecting&&e.target.classList.add('active')),{threshold:.1});
  document.querySelectorAll('.scroll-reveal').forEach(el=>obs.observe(el));
</script>

</body>
</html>
