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

fetch('https://api.football-data.org/v4/matches', {
    headers: { 'X-Auth-Token': 'YOUR_API_KEY' } // هدا مفتاح تديه كي تسجل في موقعهم
})
.then(response => response.json())
.then(data => {
    console.log(data); // هنا تخرجلك كامل مباريات اليوم
    // تقدر تعرضها في الصفحة باستعمال "document.getElementById"
});
// دالة لجلب البيانات من الـ API
async function getFootballNews() {
    const apiKey = 'YOUR_API_KEY'; // هنا تحط الكود السري اللي تديه من الموقع
    const url = 'https://api.football-data.org/v4/matches';

    try {
        const response = await fetch(url, {
            headers: { 'X-Auth-Token': apiKey }
        });
        const data = await response.json();
        
        // هنا الكود يدور على كل ماتش ويعرضو
        let matchesHTML = '';
        data.matches.slice(0, 5).forEach(match => {
            matchesHTML += `
                <div style="border: 1px solid #ddd; margin: 10px; padding: 10px; border-radius: 10px; background: white;">
                    <p><strong>${match.homeTeam.name}</strong> ${match.score.fullTime.home} - ${match.score.fullTime.away} <strong>${match.awayTeam.name}</strong></p>
                    <span style="color: green;">الحالة: ${match.status}</span>
                </div>
            `;
        });
        document.getElementById('live-scores').innerHTML = matchesHTML;
    } catch (error) {
        console.log("كاين خطأ في جلب النتائج");
    }
}
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>كورة نيوز | أخبار الملاعب</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap" rel="stylesheet">
    
    <style>
        /* تصميم الواجهة (CSS) */
        body {
            font-family: 'Cairo', sans-serif;
            margin: 0;
            background-color: #f0f2f5;
            color: #333;
        }

        header {
            background-color: #1b5e20; /* أخضر رياضي */
            color: white;
            padding: 15px;
            text-align: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.2);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .container {
            padding: 15px;
            max-width: 800px;
            margin: auto;
        }

        /* تصميم كارت الخبر */
        .news-card {
            background: white;
            border-radius: 15px;
            margin-bottom: 20px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            transition: 0.3s;
        }

        .news-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .news-content {
            padding: 15px;
        }

        .news-content h2 {
            margin: 0 0 10px 0;
            font-size: 1.2rem;
            color: #1b5e20;
        }

        .news-content p {
            font-size: 0.9rem;
            line-height: 1.6;
            color: #555;
        }

        .badge {
            background: #e8f5e9;
            color: #2e7d32;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: bold;
        }

        footer {
            text-align: center;
            padding: 20px;
            font-size: 0.8rem;
            color: #888;
        }
    </style>
</head>
<body>

<header>
    <h1>⚽ كورة نيوز</h1>
    <p>أخبار الكرة العالمية والمحلية لحظة بلحظة</p>
</header>

<div class="container" id="news-container">
    <div class="news-card">
        <img src="https://images.unsplash.com/photo-1574629810360-7efbbe195018?auto=format&fit=crop&w=800&q=80" alt="كرة قدم">
        <div class="news-content">
            <span class="badge">أخبار عالمية</span>
            <h2>سوق الانتقالات: صفقات نارية منتظرة في الصيف</h2>
            <p>تقارير تؤكد تحرك الأندية الكبرى لضم مواهب صاعدة في الميركاتو القادم بصفقات قياسية...</p>
        </div>
    </div>

    <div class="news-card">
        <img src="https://images.unsplash.com/photo-1508098682722-e99c43a406b2?auto=format&fit=crop&w=800&q=80" alt="ملعب">
        <div class="news-content">
            <span class="badge">البطولة المحلية</span>
            <h2>تطورات المنشآت الرياضية والملاعب الجديدة</h2>
            <p>تواصل الأشغال في الملاعب الجديدة بوتيرة سريعة لضمان جاهزيتها لاستقبال المنافسات القادمة...</p>
        </div>
    </div>
</div>

<footer>
    <p>تم البرمجة بواسطة "المطور الجزائري" © 2026</p>
</footer>

<script>
    // هنا تقدر تزيد كود JavaScript مستقبلاً لجلب الأخبار تلقائياً
    console.log("الموقع جاهز للعمل!");
</script>

</body>
</html>
