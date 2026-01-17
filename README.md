<!DOCTYPE html>
<html lang="fa">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>آرایشگاه مردانه در منزل</title>
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn&display=swap" rel="stylesheet">
    <style>
        /* ======== RESET & BASE ======== */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Vazirmatn', Tahoma, sans-serif;
            background: #f5f5f5;
            color: #333;
            direction: rtl;
        }

        /* ======== HEADER ======== */
        header {
            background: linear-gradient(135deg, #222, #ff6600);
            color: #fff;
            text-align: center;
            padding: 60px 20px;
            position: relative;
            overflow: hidden;
        }
        header h1 {
            font-size: 36px;
            animation: fadeDown 1s;
        }
        header p {
            font-size: 20px;
            margin-top: 12px;
            animation: fadeUp 1s;
        }
        @keyframes fadeDown { from {opacity:0; transform: translateY(-30px);} to {opacity:1; transform: translateY(0);} }
        @keyframes fadeUp { from {opacity:0; transform: translateY(30px);} to {opacity:1; transform: translateY(0);} }

        /* ======== SECTIONS ======== */
        section {
            max-width: 960px;
            margin: 40px auto;
            background: #fff;
            padding: 30px 35px;
            border-radius: 15px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.1);
        }
        h2 {
            font-size: 28px;
            color: #ff6600;
            border-bottom: 3px solid #ff6600;
            display: inline-block;
            padding-bottom: 6px;
            margin-bottom: 25px;
        }

        /* ======== SERVICES LIST ======== */
        ul { list-style: none; padding: 0; }
        ul li {
            margin: 14px 0;
            font-size: 18px;
            padding-left: 25px;
            position: relative;
            transition: transform 0.3s;
        }
        ul li:hover { transform: scale(1.05); }
        ul li::before {
            content: "✔";
            position: absolute;
            left: 0;
            color: #ff6600;
            font-size: 18px;
        }

        /* ======== SLIDER ======== */
        .slider {
            position: relative;
            width: 100%;
            max-height: 420px;
            overflow: hidden;
            border-radius: 15px;
            margin: 25px 0;
        }
        .slides img {
            width: 100%;
            position: absolute;
            opacity: 0;
            transition: opacity 1s ease-in-out;
            border-radius: 15px;
        }
        .slides img.active { opacity: 1; }

        .slider-buttons {
            position: absolute;
            top: 50%;
            width: 100%;
            display: flex;
            justify-content: space-between;
            transform: translateY(-50%);
            pointer-events: none;
        }
        .slider-buttons button {
            pointer-events: all;
            background-color: rgba(0,0,0,0.6);
            border: none;
            color: #fff;
            font-size: 28px;
            padding: 12px 18px;
            border-radius: 50%;
            cursor: pointer;
            transition: 0.3s;
        }
        .slider-buttons button:hover { background-color: #ff6600; }

        /* ======== GALLERY ======== */
        .gallery {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            margin-top: 20px;
        }
        .gallery img {
            width: calc(33% - 10px);
            border-radius: 12px;
            transition: transform 0.3s;
            cursor: pointer;
        }
        .gallery img:hover { transform: scale(1.05); }

        /* ======== FORM ======== */
        form { display: flex; flex-direction: column; }
        form input, form select, form textarea {
            padding: 12px;
            margin: 10px 0;
            border-radius: 8px;
            border: 1px solid #ccc;
            font-size: 16px;
            transition: 0.3s;
        }
        form input:focus, form select:focus, form textarea:focus { border-color: #ff6600; outline: none; }
        form button {
            background-color: #ff6600;
            color: #fff;
            border: none;
            padding: 15px;
            font-size: 18px;
            border-radius: 10px;
            cursor: pointer;
            transition: 0.3s;
        }
        form button:hover { background-color: #e65c00; }

        /* ======== CONTACT ======== */
        .contact {
            text-align: center;
            margin-top: 30px;
            position: sticky;
            bottom: 0;
            background: #fff;
            padding: 10px 0;
            box-shadow: 0 -3px 15px rgba(0,0,0,0.1);
            z-index: 10;
        }
        .contact a {
            display: inline-block;
            margin: 8px;
            padding: 12px 28px;
            background-color: #25D366;
            color: #fff;
            text-decoration: none;
            font-size: 18px;
            border-radius: 10px;
            transition: 0.3s;
        }
        .contact a:hover { background-color: #128C7E; }

        footer {
            text-align: center;
            padding: 20px;
            background-color: #222;
            color: #fff;
            margin-top: 35px;
            border-radius: 0 0 15px 15px;
        }

        @media (max-width: 800px) {
            .gallery img { width: calc(50% - 10px); }
        }
        @media (max-width: 500px) {
            .gallery img { width: 100%; }
            header h1 { font-size: 28px; }
            header p { font-size: 16px; }
            .slides img { max-height: 300px; }
        }
    </style>
</head>
<body>

<header>
    <h1>آرایشگاه مردانه در منزل</h1>
    <p>خدمات حرفه‌ای اصلاح و مدل‌دهی در راحتی خانه شما</p>
</header>

<section>
    <h2>خدمات ما</h2>
    <ul>
        <li>فید (Fade) حرفه‌ای</li>
        <li>مرتب‌سازی ریش و سبیل</li>
        <li>اصلاح کودک و سالمند</li>
        <li>مدل‌دهی طبق سلیقه شما</li>
        <li>حضور در منزل شما</li>
        <li>مناسب برای افراد پرمشغله</li>
        <li>قیمت منصفانه</li>
        <li>وقت‌دهی سریع</li>
        <li>رعایت کامل بهداشت</li>
    </ul>
</section>

<section>
    <h2>نمونه کارها</h2>
    <div class="slider">
        <div class="slides">
            <img src="sample1.jpg" class="active" alt="نمونه کار ۱">
            <img src="sample2.jpg" alt="نمونه کار ۲">
            <img src="sample3.jpg" alt="نمونه کار ۳">
        </div>
        <div class="slider-buttons">
            <button id="prev">&#10094;</button>
            <button id="next">&#10095;</button>
        </div>
    </div>
    <div class="gallery">
        <img src="sample1.jpg" alt="نمونه ۱">
        <img src="sample2.jpg" alt="نمونه ۲">
        <img src="sample3.jpg" alt="نمونه ۳">
        <img src="sample4.jpg" alt="نمونه ۴">
        <img src="sample5.jpg" alt="نمونه ۵">
        <img src="sample6.jpg" alt="نمونه ۶">
    </div>
</section>

<section>
    <h2>رزرو وقت</h2>
    <form onsubmit="alert('رزرو شما با موفقیت ثبت شد!'); return false;">
        <input type="text" placeholder="نام شما" required>
        <input type="tel" placeholder="شماره تماس" required>
        <select required>
            <option value="">نوع خدمات</option>
            <option value="fade">فید (Fade)</option>
            <option value="beard">مرتب‌سازی ریش و سبیل</option>
            <option value="child">اصلاح کودک</option>
            <option value="senior">اصلاح سالمند</option>
            <option value="styling">مدل‌دهی طبق سلیقه شما</option>
        </select>
        <textarea placeholder="توضیحات اضافی" rows="3"></textarea>
        <button type="submit">ثبت رزرو</button>
    </form>
</section>

<div class="contact">
    <a href="tel:0773853077">📞 تماس مستقیم: 0773853077</a>
    <a href="https://wa.me/93773853077" target="_blank">💬 واتس‌اپ</a>
</div>

<footer>
    © 2026 آرایشگاه مردانه در منزل
</footer>

<script>
    // ======== SLIDER ========
    const slides = document.querySelectorAll('.slides img');
    const prevBtn = document.getElementById('prev');
    const nextBtn = document.getElementById('next');
    let current = 0;

    function showSlide(i) {
        slides.forEach(img => img.classList.remove('active'));
        current = (i + slides.length) % slides.length;
        slides[current].classList.add('active');
    }

    prevBtn.addEventListener('click', () => showSlide(current - 1));
    nextBtn.addEventListener('click', () => showSlide(current + 1));
    setInterval(() => showSlide(current + 1), 5000);

</script>

</body>
</html>
