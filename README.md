<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>فصحى سما | Arabia Way</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&family=Poppins:wght@400;600&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Cairo', sans-serif; transition: all 0.4s ease; }
      .english-mode { font-family: 'Poppins', sans-serif; }
        
        /* تدرج لوني دافئ مع صورة خلفية تعبر عن التعليم */
        .hero-bg {
            background: linear-gradient(rgba(69, 26, 3, 0.8), rgba(120, 53, 15, 0.8)), 
                        url('https://images.unsplash.com/photo-1588072432836-e10032774350?ixlib=rb-1.2.1&auto=format&fit=crop&w=1352&q=80');
            background-size: cover;
            background-position: center;
        }
        
        .course-card { transition: all 0.3s ease; border-bottom: 4px solid #d97706; }
        .course-card:hover { transform: translateY(-10px); shadow: 2xl; }
        .warm-btn { background: linear-gradient(to right, #78350f, #451a03); }
    </style>
</head>
<body class="bg-orange-50 text-stone-900">

    <nav class="bg-white/90 backdrop-blur shadow-md sticky top-0 z-50 border-b border-amber-200">
        <div class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="text-2xl font-bold text-orange-950" id="logo">أكاديمية فصحى سما</div>
            <div class="flex items-center space-x-4 gap-2">
                <button onclick="toggleLanguage()" id="langBtn" class="bg-amber-100 text-amber-900 px-4 py-2 rounded-xl font-bold hover:bg-amber-200 transition">English</button>
                <a href="https://wa.me/+972569785412" class="bg-green-600 text-white px-4 py-2 rounded-xl flex items-center shadow-lg">
                    <span id="contactNav">تواصل معنا</span>
                </a>
            </div>
        </div>
    </nav>

    <header class="hero-bg text-white py-28 px-6 text-center shadow-2xl">
        <h1 class="text-5xl md:text-7xl font-bold mb-6 text-amber-400 drop-shadow-lg" id="heroTitle">تعلّم العربية ببراعة</h1>
        <p class="text-xl md:text-2xl mb-10 opacity-95 text-orange-50 max-w-3xl mx-auto leading-relaxed" id="heroSub">بوابتك الموثوقة لإتقان لغة الضاد، العلوم الشرعية، والقرآن الكريم أونلاين</p>
        <a href="#register" class="bg-amber-500 text-orange-950 px-12 py-4 rounded-full font-bold text-xl hover:bg-amber-400 transition inline-block shadow-2xl transform hover:scale-105" id="heroBtn">سجل الآن</a>
    </header>

    <section class="container mx-auto py-20 px-6">
        <h2 class="text-4xl font-bold text-center mb-16 text-orange-950" id="mainTitle">دوراتنا التعليمية</h2>
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-10">
            
            <div class="course-card bg-white rounded-3xl shadow-lg p-8">
                <div class="text-3xl mb-4">🌙</div>
                <h3 class="font-bold text-2xl mb-3 text-orange-900" id="c1_t">حفظ أجزاء (عمّ، تبارك، قد سمع)</h3>
                <p class="text-stone-600 mb-6 leading-relaxed" id="c1_d">برنامج مكثف للحفظ والمراجعة مع ضبط التجويد خلال شهر رمضان.</p>
                <button onclick="selectCourse('حفظ أجزاء (عم، تبارك، قد سمع)')" class="w-full py-3 warm-btn text-amber-50 rounded-2xl font-bold reg-btn">سجل الآن</button>
            </div>

            <div class="course-card bg-white rounded-3xl shadow-lg p-8">
                <div class="text-3xl mb-4">📖</div>
                <h3 class="font-bold text-2xl mb-3 text-orange-900" id="c2_t">سورة البقرة ومتشابهاتها</h3>
                <p class="text-stone-600 mb-6 leading-relaxed" id="c2_d">دورة متخصصة لربط الآيات وتثبيت الحفظ باستخدام تقنيات المتشابهات.</p>
                <button onclick="selectCourse('سورة البقرة ومتشابهاتها')" class="w-full py-3 warm-btn text-amber-50 rounded-2xl font-bold reg-btn">سجل الآن</button>
            </div>

            <div class="course-card bg-white rounded-3xl shadow-lg p-8">
                <div class="text-3xl mb-4">👶</div>
                <h3 class="font-bold text-2xl mb-3 text-orange-900" id="c3_t">نور البيان للأطفال</h3>
                <p class="text-stone-600 mb-6 leading-relaxed" id="c3_d">تأسيس لغوي شامل للأطفال لتمكينهم من قراءة القرآن الكريم بطلاقة.</p>
                <button onclick="selectCourse('نور البيان للأطفال')" class="w-full py-3 warm-btn text-amber-50 rounded-2xl font-bold reg-btn">سجل الآن</button>
            </div>

            <div class="course-card bg-white rounded-3xl shadow-lg p-8">
                <div class="text-3xl mb-4">🌍</div>
                <h3 class="font-bold text-2xl mb-3 text-orange-900" id="c4_t">العربية لغير الناطقين بها</h3>
                <p class="text-stone-600 mb-6 leading-relaxed" id="c4_d">منهاج عالمي لتعليم اللغة العربية لغير العرب بأساليب حديثة وتفاعلية.</p>
                <button onclick="selectCourse('العربية للأعاجم')" class="w-full py-3 warm-btn text-amber-50 rounded-2xl font-bold reg-btn">سجل الآن</button>
            </div>

            <div class="course-card bg-white rounded-3xl shadow-lg p-8">
                <div class="text-3xl mb-4">⚖️</div>
                <h3 class="font-bold text-2xl mb-3 text-orange-900" id="c5_t">كورس المواد الشرعية</h3>
                <p class="text-stone-600 mb-6 leading-relaxed" id="c5_d">تعلم الفقه، العقيدة، والحديث بأسلوب مبسط يناسب كافة الأعمار.</p>
                <button onclick="selectCourse('المواد الشرعية')" class="w-full py-3 warm-btn text-amber-50 rounded-2xl font-bold reg-btn">سجل الآن</button>
            </div>

            <div class="course-card bg-white rounded-3xl shadow-lg p-8">
                <div class="text-3xl mb-4">🕌</div>
                <h3 class="font-bold text-2xl mb-3 text-orange-900" id="c6_t">كورس القرآن الكريم</h3>
                <p class="text-stone-600 mb-6 leading-relaxed" id="c6_d">تصحيح تلاوة، حفظ، وتجويد مع معلمين ومعلمات مجازين.</p>
                <button onclick="selectCourse('كورس القرآن الكريم')" class="w-full py-3 warm-btn text-amber-50 rounded-2xl font-bold reg-btn">سجل الآن</button>
            </div>

        </div>
    </section>

    <section id="register" class="bg-amber-100 py-20 px-6">
        <div class="max-w-2xl mx-auto bg-white p-10 rounded-[3rem] shadow-2xl border-2 border-amber-300">
            <h
               
