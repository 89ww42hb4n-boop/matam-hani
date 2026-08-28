# matam-hani<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>مطعم هني للأكلات الشعبية</title>

<style>

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: Tahoma, Arial, sans-serif;
    background: #fbf5e9;
    color: #3b2418;
}

/* الهيدر */

header {
    background: linear-gradient(135deg, #6e281b, #b85b2d);
    color: white;
    text-align: center;
    padding: 60px 20px;
}

header h1 {
    font-size: 48px;
    margin-bottom: 10px;
}

header p {
    font-size: 20px;
}

/* المحتوى */

.container {
    max-width: 1100px;
    margin: auto;
    padding: 45px 20px;
}

.title {
    text-align: center;
    margin-bottom: 35px;
}

.title h2 {
    color: #7d2f20;
    font-size: 34px;
}

.title p {
    color: #765e50;
    margin-top: 5px;
}

/* المنيو */

.menu {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 25px;
}

.card {
    background: white;
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 0 8px 25px rgba(0,0,0,0.10);
    transition: 0.3s;
    border: 1px solid #ead9c2;
}

.card:hover {
    transform: translateY(-7px);
}

.card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
}

.card-content {
    padding: 20px;
    text-align: center;
}

.card h3 {
    font-size: 25px;
    color: #54291d;
    margin-bottom: 8px;
}

.card p {
    color: #7b6659;
    font-size: 14px;
    margin-bottom: 12px;
}

.price {
    color: #b14d25;
    font-size: 21px;
    font-weight: bold;
}

/* التواصل */

.contact {
    margin-top: 50px;
    background: #fff0d4;
    border: 1px solid #e8cda4;
    border-radius: 22px;
    padding: 35px 20px;
    text-align: center;
}

.contact h2 {
    color: #7d2f20;
    font-size: 29px;
}

.contact p {
    margin-top: 8px;
}

.whatsapp {
    display: inline-block;
    margin-top: 20px;
    background: #25D366;
    color: white;
    text-decoration: none;
    padding: 14px 30px;
    border-radius: 50px;
    font-size: 18px;
    font-weight: bold;
    transition: 0.2s;
}

.whatsapp:hover {
    transform: scale(1.05);
}

/* الاتصال */

.call {
    display: inline-block;
    margin-top: 12px;
    background: #7d2f20;
    color: white;
    text-decoration: none;
    padding: 12px 25px;
    border-radius: 50px;
    font-weight: bold;
}

/* الفوتر */

footer {
    margin-top: 50px;
    background: #3b2418;
    color: white;
    text-align: center;
    padding: 25px;
}

/* الجوال */

@media (max-width: 600px) {

    header h1 {
        font-size: 36px;
    }

    header p {
        font-size: 17px;
    }

    .title h2 {
        font-size: 28px;
    }

}

</style>
</head>

<body>


<!-- واجهة الموقع -->

<header>

    <h1>مطعم هني 🍽️</h1>

    <p>
        للأكلات الشعبية السعودية 🇸🇦
    </p>

</header>



<main class="container">


<!-- عنوان المنيو -->

<div class="title">

    <h2>
        منيو هني
    </h2>

    <p>
        أكلات شعبية بطعم البيت الأصيل
    </p>

</div>



<!-- الأكلات -->

<div class="menu">


<!-- مرقوق -->

<div class="card">

    <img
    src="https://img-global.cpcdn.com/recipes/a2983a2bee343552/680x781cq80/%D8%A7%D9%84%D8%B5%D9%88%D8%B1%D8%A9-%D8%A7%D9%84%D8%B1%D8%A6%D9%8A%D8%B3%D9%8A%D8%A9-%D9%84%D9%88%D8%B5%D9%81%D8%A9%D9%85%D8%B1%D9%82%D9%88%D9%82.jpg"
    alt="مرقوق">

    <div class="card-content">

        <h3>مرقوق</h3>

        <p>
            مرقوق شعبي باللحم والخضار
        </p>

        <div class="price">
            20 ريال
        </div>

    </div>

</div>



<!-- جريش -->

<div class="card">

    <img
    src="https://kitchen.sayidaty.net/sites/default/files/styles/800x500/public/2025-03/%D8%AC%D8%B1%D9%8A%D8%B4%20%D8%A7%D9%84%D8%AF%D8%AC%D8%A7%D8%AC.jpg"
    alt="جريش">

    <div class="card-content">

        <h3>جريش</h3>

        <p>
            جريش سعودي بطعم البيت الأصيل
        </p>

        <div class="price">
            18 ريال
        </div>

    </div>

</div>



<!-- منسف -->

<div class="card">

    <img
    src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/85/Mansaf.jpg/960px-Mansaf.jpg"
    alt="منسف">

    <div class="card-content">

        <h3>منسف</h3>

        <p>
            منسف لحم مع الأرز والمكسرات
        </p>

        <div class="price">
            35 ريال
        </div>

    </div>

</div>



<!-- كرونة -->

<div class="card">

    <img
    src="https://images.unsplash.com/photo-1551892374-ecf8754cf8b0?auto=format&fit=crop&w=900&q=80"
    alt="كرونة">

    <div class="card-content">

        <h3>كرونة</h3>

        <p>
            كرونة لذيذة بطابع هني
        </p>

        <div class="price">
            15 ريال
        </div>

    </div>

</div>



<!-- كبسة -->

<div class="card">

    <img
    src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/7b/Kabsa.jpg/960px-Kabsa.jpg"
    alt="كبسة">

    <div class="card-content">

        <h3>كبسة</h3>

        <p>
            كبسة سعودية بالدجاج والأرز
        </p>

        <div class="price">
            25 ريال
        </div>

    </div>

</div>


</div>



<!-- التواصل -->

<div class="contact">

    <h2>
        اطلب من مطعم هني 📞
    </h2>

    <p>
        للتواصل والطلبات
    </p>


    <!-- واتساب -->

    <a
    class="whatsapp"
    href="https://wa.me/966555628001"
    target="_blank">

        💬 تواصل معنا عبر واتساب

    </a>


    <br>


    <!-- اتصال -->

    <a
    class="call"
    href="tel:0555628001">

        📞 0555628001

    </a>

</div>


</main>



<footer>

    © 2026 مطعم هني للأكلات الشعبية

</footer>


</body>
</html>