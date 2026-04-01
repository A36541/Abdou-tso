<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أخبار الكرة العالمية</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f4f4f4; margin: 0; padding: 0; }
        header { background: #1e7e34; color: white; padding: 20px; text-align: center; }
        .container { display: flex; flex-wrap: wrap; justify-content: center; padding: 20px; }
        .news-card { background: white; margin: 10px; width: 300px; border-radius: 8px; overflow: hidden; box-shadow: 0 4px 8px rgba(0,0,0,0.1); }
        .news-card img { width: 100%; height: 200px; object-fit: cover; }
        .news-card h3 { padding: 15px; font-size: 18px; color: #333; }
        .news-card p { padding: 0 15px 15px; color: #666; font-size: 14px; }
        footer { text-align: center; padding: 20px; background: #333; color: white; }
    </style>
</head>
<body>

<header>
    <h1>كورة نيوز ⚽</h1>
    <p>آخر أخبار الملاعب بين يديك</p>
</header>

<div class="container">
    <div class="news-card">
        <img src="https://via.placeholder.com/300x200" alt="صورة الخبر">
        <h3>مباراة القمة تنتهي بالتعادل</h3>
        <p>شهدت مباراة الأمس إثارة كبيرة بين الفريقين وسط حضور جماهيري غفير...</p>
    </div>

    <div class="news-card">
        <img src="https://via.placeholder.com/300x200" alt="صورة الخبر">
        <h3>انتقال مفاجئ للنجم الصاعد</h3>
        <p>تقارير صحفية تؤكد اقتراب رحيل هداف الدوري إلى نادي العاصمة...</p>
    </div>
</div>

<footer>
    <p>جميع الحقوق محفوظة © 2024</p>
</footer>

</body>
</html>
// هاد الكود يروح يجيب البيانات من السيرفر
async function getLiveScores() {
    try {
        // هنا نحطو الرابط تاع الـ API (مثال فقط)
        const response = await fetch('https://api.footy-results.com/v1/live');
        const data = await response.json();

        // هنا نقولو للكود كيفاش يعرض النتائج في الصفحة
        let output = '<h2>نتائج حية 🔴</h2>';
        data.matches.forEach(match => {
            output += `
                <div class="match-card">
                    <span>${match.homeTeam} ${match.score} ${match.awayTeam}</span>
                </div>
            `;
        });
        document.getElementById('live-results').innerHTML = output;
    } catch (error) {
        console.log("خطأ في جلب البيانات: " + error);
    }
}

// تشغيل الدالة كي تفتح الصفحة
getLiveScores();

