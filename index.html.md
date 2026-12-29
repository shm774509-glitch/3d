```
index.html
```
<div dir="rtl"># </div>  
<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>شركة تركي للإطارات - يوكوهاما | معرض تفاعلي</title>  
  <style>  
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }  
    body { margin: 0; background: #0d0f14; color: #fff; text-align: center; overflow-x: hidden; }  
    header { padding: 20px 16px; background: #151821; border-bottom: 3px solid #e11d48; }  
    h1 { margin: 0; font-size: 1.55rem; color: #ffffff; }  
    h1 span { color: #e11d48; }  
    .badge { display: inline-block; margin-top: 10px; padding: 6px 18px; background: #e11d48; color: #fff; font-weight: bold; border-radius: 20px; font-size: 0.95rem; }  
      
    /* حاوية العرض ثلاثي الأبعاد للواجهة العريضة */  
    .stage { perspective: 1100px; padding: 22px 14px 10px; max-width: 720px; margin: auto; }  
    .card-3d {  
      position: relative;  
      border-radius: 16px;  
      overflow: hidden;  
      border: 2px solid #e11d48;  
      box-shadow: 0 20px 45px rgba(0,0,0,0.7), 0 0 25px rgba(225,29,72,0.28);  
      transform-style: preserve-3d;  
      transition: transform 0.15s ease-out;  
      background: #1a1e29;  
    }  
    .card-3d img { width: 100%; height: auto; display: block; }  
    .hint { font-size: 0.82rem; color: #9ca3af; margin-top: 10px; }  
  
    .section { padding: 16px; max-width: 600px; margin: auto; }  
    .features { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 18px; }  
    .box { background: #151821; padding: 14px; border-radius: 12px; border: 1px solid #252a37; font-size: 0.92rem; }  
      
    .size-box { background: #151821; padding: 14px; border-radius: 14px; border: 1px solid #252a37; margin-bottom: 16px; }  
    .size-box input {  
      width: 100%; padding: 12px; border-radius: 10px; border: 1px solid #374151;  
      background: #0d0f14; color: #fff; font-size: 1rem; text-align: center; margin-top: 8px;  
    }  
  
    .whatsapp-btn { display: block; width: 100%; padding: 16px; background: #25D366; color: #fff; text-decoration: none; font-size: 1.15rem; font-weight: bold; border-radius: 14px; box-shadow: 0 6px 20px rgba(37,211,102,0.35); }  
  </style>  
</head>  
<body>  
  
  <header>  
    <h1>شركة تركي للإطارات - <span>يوكوهاما</span></h1>  
    <div class="badge">يتوفر لدينا جميع الإطارات والبطاريات</div>  
  </header>  
  
  <div class="stage">  
    <div class="card-3d" id="shopCard">  
      <img src="shop.png" alt="واجهة شركة تركي للإطارات - يوكوهاما" />  
    </div>  
    <div class="hint">حرّك إصبعك على صورة المركز للتفاعل ثلاثي الأبعاد</div>  
  </div>  
  
  <div class="section">  
    <div class="features">  
      <div class="box">🛞 جميع المقاسات والماركات</div>  
      <div class="box">🔋 بطاريات أصلية بضمان</div>  
      <div class="box">🛠️ تركيب وترصيص فوري</div>  
      <div class="box">⚡ خدمة سريعة وأسعار منافسة</div>  
    </div>  
  
    <div class="size-box">  
      <label for="tireSize">اكتب مقاس إطارك أو نوع سيارتك (اختياري):</label>  
      <input type="text" id="tireSize" placeholder="مثال: 265/65R17 أو كامري 2023" />  
    </div>  
  
    <a class="whatsapp-btn" id="waBtn" href="https://wa.me" target="_blank">  
      تواصل معنا عبر واتساب الآن  
    </a>  
  </div>  
  
  <script>  
    const card = document.getElementById('shopCard');  
    function tilt(x, y, rect) {  
      const rotateY = ((x - rect.left) / rect.width - 0.5) * 22;  
      const rotateX = ((y - rect.top) / rect.height - 0.5) * -22;  
      card.style.transform = `rotateX(${rotateX}deg) rotateY(${rotateY}deg) scale(1.02)`;  
    }  
    card.addEventListener('touchmove', (e) => {  
      const rect = card.getBoundingClientRect();  
      tilt(e.touches[0].clientX, e.touches[0].clientY, rect);  
    });  
    card.addEventListener('touchend', () => {  
      card.style.transform = 'rotateX(0deg) rotateY(0deg) scale(1)';  
    });  
    card.addEventListener('mousemove', (e) => {  
      const rect = card.getBoundingClientRect();  
      tilt(e.clientX, e.clientY, rect);  
    });  
    card.addEventListener('mouseleave', () => {  
      card.style.transform = 'rotateX(0deg) rotateY(0deg) scale(1)';  
    });  
  
    const sizeInput = document.getElementById('tireSize');  
    const waBtn = document.getElementById('waBtn');  
    sizeInput.addEventListener('input', () => {  
      const size = sizeInput.value.trim();  
      const baseMsg = "السلام عليكم شركة تركي للإطارات، أرغب في الاستفسار عن";  
      const fullMsg = size ? `${baseMsg}: ${size}` : baseMsg;  
      waBtn.href = `https://wa.me{encodeURIComponent(fullMsg)}`;  
    });  
  </script>  
  
</body>  
</html>  
