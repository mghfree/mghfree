<!DOCTYPE html>
<html lang="ar" dir="rtl" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>أحمد المنصور | مطور برمجيات متكامل</title>
  
  <!-- خطوط عربية عصرية -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Fira+Code:wght@400;600&display=swap" rel="stylesheet">
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- أيقونات Font Awesome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Cairo', 'sans-serif'],
            mono: ['Fira Code', 'monospace'],
          },
          colors: {
            dark: '#0B1120',
            card: '#111827',
            primary: '#38BDF8',
            secondary: '#818CF8',
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #0B1120;
      color: #F8FAFC;
    }
    .gradient-text {
      background: linear-gradient(135deg, #38BDF8 0%, #818CF8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .glow-border {
      box-shadow: 0 0 40px -10px rgba(56, 189, 248, 0.4);
    }
    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-10px); }
    }
    .animate-float {
      animation: float 4s ease-in-out infinite;
    }
  </style>
</head>
<body class="antialiased selection:bg-primary selection:text-dark">

  <!-- الشريط العلوي (Navbar) -->
  <header class="fixed top-0 w-full z-50 bg-dark/80 backdrop-blur-md border-b border-slate-800/80">
    <div class="max-w-6xl mx-auto px-6 h-20 flex items-center justify-between">
      <a href="#" class="text-2xl font-extrabold font-mono tracking-wider text-white">
        &lt;<span class="text-primary">Dev</span>/&gt;
      </a>
      
      <nav class="hidden md:flex items-center gap-8 text-sm font-semibold text-slate-300">
        <a href="#about" class="hover:text-primary transition">نبذة عني</a>
        <a href="#skills" class="hover:text-primary transition">المهارات</a>
        <a href="#projects" class="hover:text-primary transition">المشاريع</a>
        <a href="#contact" class="hover:text-primary transition">تواصل معي</a>
      </nav>

      <a href="#contact" class="px-5 py-2.5 rounded-xl bg-primary/10 text-primary border border-primary/30 hover:bg-primary hover:text-dark font-bold text-sm transition duration-300">
        وظفني الآن
      </a>
    </div>
  </header>

  <!-- القسم الرئيسي وصورة البروفايل (Hero Section) -->
  <section id="about" class="pt-36 pb-20 px-6 relative overflow-hidden">
    <!-- خلفية ضوئية جمالية -->
    <div class="absolute top-20 right-10 w-72 h-72 bg-primary/10 rounded-full blur-3xl pointer-events-none"></div>
    <div class="absolute bottom-10 left-10 w-72 h-72 bg-secondary/10 rounded-full blur-3xl pointer-events-none"></div>

    <div class="max-w-6xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
      
      <!-- النصوص التعريفية -->
      <div class="lg:col-span-7 space-y-6 text-center lg:text-right">
        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-slate-800/80 border border-slate-700 text-xs font-semibold text-primary">
          <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
          متاح للعمل الحر والمشاريع الجديدة
        </div>

        <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold leading-tight">
          مرحباً، أنا <br />
          <span class="gradient-text">أحمد المنصور</span>
        </h1>

        <h2 class="text-xl sm:text-2xl font-bold text-slate-300 font-mono">
          Full-Stack Software Engineer
        </h2>

        <p class="text-slate-400 text-base sm:text-lg leading-relaxed max-w-2xl mx-auto lg:mx-0">
          مطور برمجيات شغوف ببناء تطبيقات الويب الحديثة والأنظمة السحابية عالية الأداء. أحوّل الأفكار المعقدة إلى منتجات رقمية سلسة، آمنة، وسريعة الاستجابة.
        </p>

        <!-- أزرار الإجراءات -->
        <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
          <a href="#projects" class="px-7 py-3.5 rounded-xl bg-gradient-to-l from-primary to-secondary text-dark font-bold shadow-lg shadow-primary/25 hover:opacity-90 transition">
            استكشف أعمالي
          </a>
          <a href="#contact" class="px-7 py-3.5 rounded-xl bg-slate-800/80 hover:bg-slate-800 border border-slate-700 text-white font-bold transition">
            تواصل معي
          </a>
        </div>

        <!-- روابط التواصل الاجتماعي -->
        <div class="flex items-center justify-center lg:justify-start gap-5 pt-4 text-slate-400 text-xl">
          <a href="https://github.com" target="_blank" class="hover:text-white transition"><i class="fab fa-github"></i></a>
          <a href="https://linkedin.com" target="_blank" class="hover:text-primary transition"><i class="fab fa-linkedin"></i></a>
          <a href="https://x.com" target="_blank" class="hover:text-white transition"><i class="fab fa-x-twitter"></i></a>
          <a href="mailto:hello@example.com" class="hover:text-secondary transition"><i class="fas fa-envelope"></i></a>
        </div>
      </div>

      <!-- صورة البروفايل الاحترافية -->
      <div class="lg:col-span-5 flex justify-center">
        <div class="relative group animate-float">
          <!-- إطار متوهج خلف الصورة -->
          <div class="absolute -inset-1.5 bg-gradient-to-tr from-primary via-secondary to-emerald-400 rounded-full blur opacity-60 group-hover:opacity-90 transition duration-500"></div>
          
          <!-- حاوية الصورة -->
          <div class="relative w-64 h-64 sm:w-80 sm:h-80 rounded-full p-2 bg-dark border-2 border-slate-700/80 glow-border overflow-hidden">
            <!-- استبدل الرابط أدناه برابط صورتك الشخصية -->
            <img 
              src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=800&q=80" 
              alt="صورة المبرمج الشخصية" 
              class="w-full h-full object-cover rounded-full grayscale-[15%] group-hover:grayscale-0 group-hover:scale-105 transition duration-500"
            />
          </div>

          <!-- شارة عائمة 1 (الخبرة) -->
          <div class="absolute -bottom-2 right-2 bg-card/95 backdrop-blur-md border border-slate-700 px-4 py-2 rounded-2xl shadow-xl flex items-center gap-2.5">
            <div class="w-8 h-8 rounded-lg bg-primary/20 text-primary flex items-center justify-center font-bold">
              <i class="fas fa-code"></i>
            </div>
            <div>
              <p class="text-xs text-slate-400">الخبرة البرمجية</p>
              <p class="text-sm font-bold text-white">+5 سنوات</p>
            </div>
          </div>

          <!-- شارة عائمة 2 (التقنيات) -->
          <div class="absolute top-6 -left-4 bg-card/95 backdrop-blur-md border border-slate-700 px-3.5 py-2 rounded-2xl shadow-xl flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-primary"></span>
            <span class="text-xs font-mono font-semibold text-slate-200">React / Node.js</span>
          </div>
        </div>
      </div>

    </div>
  </section>

  <!-- قسم المهارات التقنية (Skills) -->
  <section id="skills" class="py-20 px-6 bg-slate-900/40 border-y border-slate-800/60">
    <div class="max-w-6xl mx-auto">
      <div class="text-center mb-14">
        <h2 class="text-3xl font-extrabold mb-3">الترسانة <span class="gradient-text">التقنية</span></h2>
        <p class="text-slate-400 text-sm">الأدوات ولغات البرمجة التي أستخدمها لبناء مشاريع متكاملة</p>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-6 gap-4 text-center">
        <div class="p-5 rounded-2xl bg-card border border-slate-800 hover:border-primary/50 transition group">
          <i class="fab fa-js text-3xl text-yellow-400 mb-3 group-hover:scale-110 transition"></i>
          <h3 class="font-mono text-sm font-semibold">JavaScript</h3>
        </div>
        <div class="p-5 rounded-2xl bg-card border border-slate-800 hover:border-primary/50 transition group">
          <i class="fab fa-react text-3xl text-sky-400 mb-3 group-hover:scale-110 transition"></i>
          <h3 class="font-mono text-sm font-semibold">React / Next.js</h3>
        </div>
        <div class="p-5 rounded-2xl bg-card border border-slate-800 hover:border-primary/50 transition group">
          <i class="fab fa-node-js text-3xl text-emerald-500 mb-3 group-hover:scale-110 transition"></i>
          <h3 class="font-mono text-sm font-semibold">Node.js</h3>
        </div>
        <div class="p-5 rounded-2xl bg-card border border-slate-800 hover:border-primary/50 transition group">
          <i class="fab fa-python text-3xl text-blue-400 mb-3 group-hover:scale-110 transition"></i>
          <h3 class="font-mono text-sm font-semibold">Python</h3>
        </div>
        <div class="p-5 rounded-2xl bg-card border border-slate-800 hover:border-primary/50 transition group">
          <i class="fas fa-database text-3xl text-indigo-400 mb-3 group-hover:scale-110 transition"></i>
          <h3 class="font-mono text-sm font-semibold">PostgreSQL</h3>
        </div>
        <div class="p-5 rounded-2xl bg-card border border-slate-800 hover:border-primary/50 transition group">
          <i class="fab fa-docker text-3xl text-cyan-400 mb-3 group-hover:scale-110 transition"></i>
          <h3 class="font-mono text-sm font-semibold">Docker & Git</h3>
        </div>
      </div>
    </div>
  </section>

  <!-- قسم أبرز المشاريع (Projects) -->
  <section id="projects" class="py-20 px-6">
    <div class="max-w-6xl mx-auto">
      <div class="text-center mb-14">
        <h2 class="text-3xl font-extrabold mb-3">أحدث <span class="gradient-text">المشاريع</span></h2>
        <p class="text-slate-400 text-sm">نماذج مختارة من التطبيقات والأنظمة التي قمت بتطويرها</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <!-- مشروع 1 -->
        <div class="rounded-2xl bg-card border border-slate-800 overflow-hidden hover:border-primary/40 transition flex flex-col">
          <div class="h-44 bg-gradient-to-br from-sky-900/40 to-slate-900 flex items-center justify-center border-b border-slate-800">
            <i class="fas fa-chart-line text-5xl text-primary/80"></i>
          </div>
          <div class="p-6 flex-1 flex flex-col justify-between space-y-4">
            <div>
              <h3 class="text-xl font-bold mb-2">منصة تحليلات التجارة الإلكترونية</h3>
              <p class="text-slate-400 text-sm leading-relaxed">لوحة تحكم تفاعلية لمتابعة المبيعات والمخزون في الوقت الفعلي مع تقارير ذكية.</p>
            </div>
            <div class="pt-2">
              <div class="flex flex-wrap gap-2 mb-4 font-mono text-xs">
                <span class="px-2.5 py-1 rounded bg-slate-800 text-primary">Next.js</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-secondary">Tailwind</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-emerald-400">PostgreSQL</span>
              </div>
              <div class="flex items-center gap-4 text-sm font-semibold">
                <a href="#" class="text-primary hover:underline"><i class="fas fa-external-link-alt ml-1"></i>معاينة حية</a>
                <a href="#" class="text-slate-400 hover:text-white"><i class="fab fa-github ml-1"></i>الكود المصدري</a>
              </div>
            </div>
          </div>
        </div>

        <!-- مشروع 2 -->
        <div class="rounded-2xl bg-card border border-slate-800 overflow-hidden hover:border-primary/40 transition flex flex-col">
          <div class="h-44 bg-gradient-to-br from-indigo-900/40 to-slate-900 flex items-center justify-center border-b border-slate-800">
            <i class="fas fa-robot text-5xl text-secondary/80"></i>
          </div>
          <div class="p-6 flex-1 flex flex-col justify-between space-y-4">
            <div>
              <h3 class="text-xl font-bold mb-2">مساعد خدمة العملاء الذكي</h3>
              <p class="text-slate-400 text-sm leading-relaxed">نظام دردشة آلي مدعوم بالذكاء الاصطناعي للرد الفوري على استفسارات العملاء باللغة العربية.</p>
            </div>
            <div class="pt-2">
              <div class="flex flex-wrap gap-2 mb-4 font-mono text-xs">
                <span class="px-2.5 py-1 rounded bg-slate-800 text-primary">Python</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-secondary">FastAPI</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-sky-400">React</span>
              </div>
              <div class="flex items-center gap-4 text-sm font-semibold">
                <a href="#" class="text-primary hover:underline"><i class="fas fa-external-link-alt ml-1"></i>معاينة حية</a>
                <a href="#" class="text-slate-400 hover:text-white"><i class="fab fa-github ml-1"></i>الكود المصدري</a>
              </div>
            </div>
          </div>
        </div>

        <!-- مشروع 3 -->
        <div class="rounded-2xl bg-card border border-slate-800 overflow-hidden hover:border-primary/40 transition flex flex-col">
          <div class="h-44 bg-gradient-to-br from-emerald-900/40 to-slate-900 flex items-center justify-center border-b border-slate-800">
            <i class="fas fa-tasks text-5xl text-emerald-400/80"></i>
          </div>
          <div class="p-6 flex-1 flex flex-col justify-between space-y-4">
            <div>
              <h3 class="text-xl font-bold mb-2">تطبيق إدارة المهام والفرق</h3>
              <p class="text-slate-400 text-sm leading-relaxed">أداة تعاونية لتنظيم المشاريع البرمجية بنظام Kanban مع إشعارات فورية وتكامل مع GitHub.</p>
            </div>
            <div class="pt-2">
              <div class="flex flex-wrap gap-2 mb-4 font-mono text-xs">
                <span class="px-2.5 py-1 rounded bg-slate-800 text-primary">TypeScript</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-emerald-400">Node.js</span>
                <span class="px-2.5 py-1 rounded bg-slate-800 text-amber-400">Redis</span>
              </div>
              <div class="flex items-center gap-4 text-sm font-semibold">
                <a href="#" class="text-primary hover:underline"><i class="fas fa-external-link-alt ml-1"></i>معاينة حية</a>
                <a href="#" class="text-slate-400 hover:text-white"><i class="fab fa-github ml-1"></i>الكود المصدري</a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- قسم التواصل (Contact) -->
  <section id="contact" class="py-20 px-6 bg-slate-900/40 border-t border-slate-800/60">
    <div class="max-w-3xl mx-auto text-center">
      <h2 class="text-3xl font-extrabold mb-3">هل لديك مشروع <span class="gradient-text">في ذهنك؟</span></h2>
      <p class="text-slate-400 text-sm mb-8">أرسل لي تفاصيل مشروعك وسأقوم بالرد عليك في أقرب وقت ممكن</p>

      <form onsubmit="event.preventDefault(); alert('تم إرسال رسالتك بنجاح! سأتواصل معك قريباً.'); this.reset();" class="space-y-4 text-right bg-card p-8 rounded-2xl border border-slate-800">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-semibold text-slate-400 mb-1.5">الاسم الكامل</label>
            <input type="text" required placeholder="مثال: سارة خالد" class="w-full px-4 py-3 rounded-xl bg-dark border border-slate-700 focus:border-primary focus:outline-none text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-400 mb-1.5">البريد الإلكتروني</label>
            <input type="email" required placeholder="name@example.com" class="w-full px-4 py-3 rounded-xl bg-dark border border-slate-700 focus:border-primary focus:outline-none text-sm" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-400 mb-1.5">تفاصيل الرسالة</label>
          <textarea rows="4" required placeholder="اكتب تفاصيل مشروعك أو استفسارك هنا..." class="w-full px-4 py-3 rounded-xl bg-dark border border-slate-700 focus:border-primary focus:outline-none text-sm"></textarea>
        </div>
        <button type="submit" class="w-full py-3.5 rounded-xl bg-gradient-to-l from-primary to-secondary text-dark font-bold hover:opacity-90 transition">
          إرسال الرسالة <i class="fas fa-paper-plane mr-2"></i>
        </button>
      </form>
    </div>
  </section>

  <!-- التذييل (Footer) -->
  <footer class="py-8 text-center text-slate-500 text-xs border-t border-slate-800/80">
    <p>© 2026 جميع الحقوق محفوظة — تم التطوير بكل شغف بواسطة <span class="text-slate-300 font-semibold">أحمد المنصور</span></p>
  </footer>

</body>
</html>
