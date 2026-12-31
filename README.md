# nono_geftt
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>إلى حبيبتي رانيا ❤️</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Tajawal & Amiri -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400;1,700&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Tajawal', 'sans-serif'],
                        romantic: ['Amiri', 'serif'],
                    },
                    colors: {
                        cream: '#FFF9F5',
                        blush: '#FFE4EC',
                        pastelPink: '#FFB8CE',
                        roseGold: '#B76E79',
                        deepRose: '#9E4B5E',
                        softText: '#5C3D46'
                    },
                    boxShadow: {
                        'soft': '0 10px 30px -10px rgba(183, 110, 121, 0.25)',
                        'glow': '0 0 25px rgba(255, 184, 206, 0.6)',
                    }
                }
            }
        }
    </script>

    <style>
        /* خلفية ناعمة ومتدرجة */
        body {
            background: linear-gradient(135deg, #FFF9F5 0%, #FFEAF0 50%, #FFF5EE 100%);
            color: #5C3D46;
            overflow-x: hidden;
        }

        /* أنيميشن القلوب العائمة في الخلفية */
        .floating-hearts-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .bg-heart {
            position: absolute;
            bottom: -10vh;
            color: rgba(255, 143, 177, 0.35);
            animation: floatUp linear infinite;
            user-select: none;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(0) rotate(0deg) scale(0.8);
                opacity: 0;
            }
            15% {
                opacity: 0.7;
            }
            85% {
                opacity: 0.5;
            }
            100% {
                transform: translateY(-120vh) rotate(360deg) scale(1.2);
                opacity: 0;
            }
        }

        /* تصميم الظرف التفاعلي (Love Letter Envelope) */
        .envelope-wrapper {
            perspective: 1000px;
            cursor: pointer;
        }

        .envelope {
            position: relative;
            width: 100%;
            max-width: 360px;
            height: 230px;
            margin: 0 auto;
            background: #F8CBD8;
            border-radius: 12px;
            box-shadow: 0 15px 35px rgba(183, 110, 121, 0.25);
            transition: transform 0.4s ease;
        }

        .envelope-wrapper:hover .envelope:not(.open) {
            transform: translateY(-6px);
        }

        /* غطاء الظرف العلوي */
        .envelope-flap {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #F3B3C6;
            clip-path: polygon(0 0, 100% 0, 50% 56%);
            transform-origin: top;
            transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1), z-index 0.2s 0.2s;
            z-index: 4;
            border-radius: 12px 12px 0 0;
        }

        /* جسم الظرف الأمامي */
        .envelope-pocket {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #FFD6E2;
            clip-path: polygon(0 0, 50% 52%, 100% 0, 100% 100%, 0 100%);
            z-index: 3;
            border-radius: 12px;
            box-shadow: inset 0 0 15px rgba(183, 110, 121, 0.15);
        }

        /* ختم القلب */
        .wax-seal {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 48px;
            height: 48px;
            background: linear-gradient(135deg, #D47A8A, #B76E79);
            border-radius: 50%;
            z-index: 5;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 22px;
            box-shadow: 0 4px 12px rgba(158, 75, 94, 0.4);
            transition: all 0.4s ease;
        }

        /* الرسالة داخل الظرف */
        .letter {
            position: absolute;
            bottom: 8px;
            left: 5%;
            width: 90%;
            height: 90%;
            background: #FFFDFB;
            border-radius: 10px;
            padding: 18px;
            z-index: 2;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
            border: 1px solid #F6D5DF;
            transition: transform 0.7s cubic-bezier(0.34, 1.56, 0.64, 1), height 0.5s ease;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            justify-content: center;
            text-align: center;
        }

        /* حالة الفتح */
        .envelope.open .envelope-flap {
            transform: rotateX(180deg);
            z-index: 1;
        }

        .envelope.open .wax-seal {
            opacity: 0;
            transform: translate(-50%, -50%) scale(0.3);
            pointer-events: none;
        }

        .envelope.open .letter {
            transform: translateY(-95px);
            z-index: 5;
            height: 250px;
            box-shadow: 0 20px 40px rgba(183, 110, 121, 0.3);
        }

        @media (min-width: 640px) {
            .envelope {
                max-width: 420px;
                height: 260px;
            }
            .envelope.open .letter {
                transform: translateY(-110px);
                height: 280px;
            }
        }

        /* نبض القلب اللطيف */
        .heart-pulse {
            animation: pulseSoft 1.8s infinite ease-in-out;
        }

        @keyframes pulseSoft {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.12); }
        }

        /* تأثير انتقال النص في مولد الرسايل */
        .fade-text {
            transition: opacity 0.35s ease, transform 0.35s ease;
        }

        .fade-out {
            opacity: 0;
            transform: translateY(8px) scale(0.98);
        }

        /* جزيئات القلوب عند الضغط */
        .burst-heart {
            position: fixed;
            pointer-events: none;
            z-index: 9999;
            font-size: 20px;
            animation: burstFly 1s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        @keyframes burstFly {
            0% {
                transform: translate(0, 0) scale(0.6);
                opacity: 1;
            }
            100% {
                transform: translate(var(--tx), var(--ty)) rotate(var(--rot)) scale(1.2);
                opacity: 0;
            }
        }

        /* تخصيص شريط التمرير للرسالة */
        .letter::-webkit-scrollbar {
            width: 4px;
        }
        .letter::-webkit-scrollbar-thumb {
            background: #F3B3C6;
            border-radius: 10px;
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-pastelPink selection:text-deepRose">

    <!-- خلفية القلوب العائمة -->
    <div id="hearts-bg" class="floating-hearts-container" aria-hidden="true"></div>

    <!-- المحتوى الرئيسي -->
    <main class="relative z-10 max-w-4xl mx-auto px-4 sm:px-6 py-10 sm:py-16 space-y-20 sm:space-y-28">

        <!-- 1. قسم الهيرو (Hero Section) -->
        <header class="text-center pt-4 sm:pt-8 space-y-5">
            <div class="inline-flex items-center gap-2 bg-white/70 backdrop-blur-sm px-4 py-1.5 rounded-full shadow-sm border border-pastelPink/40 text-roseGold text-sm font-medium">
                <span>مكان صغير معمول عشانك</span>
                <span class="heart-pulse inline-block">💕</span>
            </div>

            <h1 class="font-romantic text-5xl sm:text-7xl font-bold text-deepRose leading-tight drop-shadow-sm">
                إلى حبيبتي رانيا
            </h1>

            <p class="text-lg sm:text-2xl text-softText/90 max-w-xl mx-auto leading-relaxed font-medium">
                كل تفصيلة في الموقع ده معمولة عشان تفكرك قد إيه إنتي أغلى حاجة في حياتي، وإن ضحكتك هي السبب في كل حاجة حلوة بشوفها.
            </p>

            <div class="pt-3 flex justify-center items-center gap-3 text-roseGold/70">
                <span class="h-px w-12 bg-pastelPink"></span>
                <span class="text-xl">✨ ❤️ ✨</span>
                <span class="h-px w-12 bg-pastelPink"></span>
            </div>
        </header>

        <!-- 2. قسم الظرف التفاعلي (Interactive Love Letter) -->
        <section class="text-center space-y-8 pt-6">
            <div class="space-y-2">
                <h2 class="text-2xl sm:text-3xl font-bold text-deepRose">
                    عندك رسالة سرية 💌
                </h2>
                <p id="envelope-hint" class="text-sm sm:text-base text-roseGold font-medium">
                    دوسي على الظرف عشان تفتحيه وتقري اللي جواه
                </p>
            </div>

            <!-- حاوية الظرف مع مساحة إضافية للأعلى عند الفتح -->
            <div class="pt-20 sm:pt-24 pb-6 px-2">
                <div class="envelope-wrapper" id="envelopeWrapper" role="button" tabindex="0" aria-label="افتحي الرسالة">
                    <div class="envelope" id="envelope">
                        <div class="envelope-flap"></div>
                        <div class="wax-seal">❤️</div>
                        
                        <!-- نص الرسالة داخل الظرف -->
                        <div class="letter">
                            <p class="font-romantic text-xl sm:text-2xl text-deepRose font-bold mb-2">
                                يا أحلى رانيا في الدنيا،
                            </p>
                            <p class="text-sm sm:text-base text-softText leading-relaxed">
                                يمكن الكلام ميقدرش يوصف ربع اللي في قلبي ليكي، بس عايزك تبقي متأكدة إن وجودك في حياتي هو أحلى صدفة وأجمل نعمة ربنا رزقني بيها. كل يوم بيزيد حبي ليكي أكتر من اللي قبله، وبتمنى أعيش عمري كله وأنا جنبك، أشوف ضحكتك وأكون سبب فيها دايماً.
                            </p>
                            <p class="font-romantic text-lg text-roseGold font-bold mt-3">
                                بحبك أوي أوي ❤️
                            </p>
                        </div>
                        
                        <div class="envelope-pocket"></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. شبكة الكروت الرومانسية (Cute Romantic Cards Grid) -->
        <section class="space-y-8">
            <div class="text-center space-y-2">
                <h2 class="text-2xl sm:text-3xl font-bold text-deepRose">
                    حاجات صغيرة بتفكرني بيكي 🌸
                </h2>
                <p class="text-sm sm:text-base text-softText/80">
                    شوية كلام بسيط طالع من القلب لقلبك
                </p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5 sm:gap-6">
                <!-- كارت 1 -->
                <article class="bg-white/80 backdrop-blur-sm p-6 rounded-3xl shadow-soft border border-pastelPink/40 hover:-translate-y-1.5 transition-transform duration-300 text-center space-y-3">
                    <div class="w-12 h-12 mx-auto bg-blush rounded-2xl flex items-center justify-center text-2xl shadow-sm">
                        😊
                    </div>
                    <h3 class="font-bold text-deepRose text-lg">ضحكتك</h3>
                    <p class="text-softText text-sm sm:text-base leading-relaxed">
                        ضحكتك لوحدها كفيلة تصلحلي يومي كله وتنسيني أي تعب أو ضغط في الدنيا.
                    </p>
                </article>

                <!-- كارت 2 -->
                <article class="bg-white/80 backdrop-blur-sm p-6 rounded-3xl shadow-soft border border-pastelPink/40 hover:-translate-y-1.5 transition-transform duration-300 text-center space-y-3">
                    <div class="w-12 h-12 mx-auto bg-blush rounded-2xl flex items-center justify-center text-2xl shadow-sm">
                        ✨
                    </div>
                    <h3 class="font-bold text-deepRose text-lg">طيبة قلبك</h3>
                    <p class="text-softText text-sm sm:text-base leading-relaxed">
                        أكتر حاجة بحبها فيكي حنيتك وقلبك الأبيض اللي مفيش منه اتنين.
                    </p>
                </article>

                <!-- كارت 3 -->
                <article class="bg-white/80 backdrop-blur-sm p-6 rounded-3xl shadow-soft border border-pastelPink/40 hover:-translate-y-1.5 transition-transform duration-300 text-center space-y-3">
                    <div class="w-12 h-12 mx-auto bg-blush rounded-2xl flex items-center justify-center text-2xl shadow-sm">
                        🌙
                    </div>
                    <h3 class="font-bold text-deepRose text-lg">الأمان معاكي</h3>
                    <p class="text-softText text-sm sm:text-base leading-relaxed">
                        لما بتكلم معاكي بحس إني في بيتي، الدنيا بتهدى وقلبي بيرتاح جداً.
                    </p>
                </article>

                <!-- كارت 4 -->
                <article class="bg-white/80 backdrop-blur-sm p-6 rounded-3xl shadow-soft border border-pastelPink/40 hover:-translate-y-1.5 transition-transform duration-300 text-center space-y-3">
                    <div class="w-12 h-12 mx-auto bg-blush rounded-2xl flex items-center justify-center text-2xl shadow-sm">
                        🎶
                    </div>
                    <h3 class="font-bold text-deepRose text-lg">صوتك</h3>
                    <p class="text-softText text-sm sm:text-base leading-relaxed">
                        صوتك أحلى موسيقى ممكن أسمعها في يومي، هو اللي بيبدأ ويختم بيه يومي.
                    </p>
                </article>

                <!-- كارت 5 -->
                <article class="bg-white/80 backdrop-blur-sm p-6 rounded-3xl shadow-soft border border-pastelPink/40 hover:-translate-y-1.5 transition-transform duration-300 text-center space-y-3">
                    <div class="w-12 h-12 mx-auto bg-blush rounded-2xl flex items-center justify-center text-2xl shadow-sm">
                        🌷
                    </div>
                    <h3 class="font-bold text-deepRose text-lg">تفاصيلك</h3>
                    <p class="text-softText text-sm sm:text-base leading-relaxed">
                        بحب كل تفاصيلك الصغيرة، طريقتك في الكلام، اهتمامك، وحتى زعلك الكيوت.
                    </p>
                </article>

                <!-- كارت 6 -->
                <article class="bg-white/80 backdrop-blur-sm p-6 rounded-3xl shadow-soft border border-pastelPink/40 hover:-translate-y-1.5 transition-transform duration-300 text-center space-y-3">
                    <div class="w-12 h-12 mx-auto bg-blush rounded-2xl flex items-center justify-center text-2xl shadow-sm">
                        💍
                    </div>
                    <h3 class="font-bold text-deepRose text-lg">إحنا سوا</h3>
                    <p class="text-softText text-sm sm:text-base leading-relaxed">
                        أحلى حاجة في المستقبل إني شايفه كله معاكي، وإحنا إيدينا في إيدين بعض.
                    </p>
                </article>
            </div>
        </section>

        <!-- 4. مولد الرسايل التفاعلي (Message for you today) -->
        <section class="bg-white/85 backdrop-blur-md rounded-3xl p-8 sm:p-12 shadow-soft border border-pastelPink/50 text-center space-y-6 relative overflow-hidden">
            <div class="space-y-2 relative z-10">
                <span class="text-3xl">💌</span>
                <h2 class="text-2xl sm:text-3xl font-bold text-deepRose">
                    رسالة ليكي النهاردة
                </h2>
                <p class="text-sm sm:text-base text-softText/80">
                    كل ما تدوسي على الزرار هتظهرلك رسالة جديدة من قلبي
                </p>
            </div>

            <!-- صندوق عرض الرسالة -->
            <div class="min-h-[110px] flex items-center justify-center bg-cream/90 rounded-2xl px-6 py-5 border border-pastelPink/40 shadow-inner">
                <p id="daily-message" class="font-romantic text-xl sm:text-3xl text-deepRose font-bold leading-relaxed fade-text">
                    "دوسي على الزرار اللي تحت يا رانيا وشوفي رسالتك النهاردة 💕"
                </p>
            </div>

            <button 
                id="generate-msg-btn"
                class="inline-flex items-center justify-center gap-2 bg-gradient-to-l from-roseGold to-deepRose text-white font-bold text-base sm:text-lg px-8 py-3.5 rounded-full shadow-md hover:shadow-glow active:scale-95 transition-all duration-200 cursor-pointer"
            >
                <span>رسالة ليكي النهاردة</span>
                <span>✨</span>
            </button>

            <p id="msg-counter" class="text-xs text-roseGold/70 font-medium">
                رسالة 0 من 10
            </p>
        </section>

        <!-- 5. الفوتر التفاعلي المرح (Playful Footer) -->
        <footer class="text-center pt-6 pb-12 space-y-6">
            <div class="bg-gradient-to-b from-white/70 to-blush/50 backdrop-blur-sm rounded-3xl p-8 sm:p-10 border border-pastelPink/50 shadow-soft space-y-6 max-w-xl mx-auto">
                <h2 class="font-romantic text-4xl sm:text-5xl font-bold text-deepRose">
                    سؤال أخير... بتحبيني؟ 🥺
                </h2>

                <div class="flex justify-center pt-2">
                    <button 
                        id="love-yes-btn"
                        class="heart-pulse bg-gradient-to-r from-[#E06C88] to-deepRose text-white font-extrabold text-xl sm:text-2xl px-12 py-4 rounded-full shadow-lg hover:shadow-glow active:scale-95 transition-all duration-200 cursor-pointer border-2 border-white/60"
                    >
                        أكيد ❤️
                    </button>
                </div>

                <!-- الرسالة السعيدة اللي بتظهر بعد الضغط -->
                <div id="love-response" class="hidden pt-2 transition-all duration-500">
                    <p class="text-lg sm:text-xl font-bold text-deepRose leading-relaxed bg-white/80 rounded-2xl py-4 px-5 border border-pastelPink/50 shadow-sm">
                        وأنا بموووت فيكي أكتر بكتير يا رانيا! ربنا يخليكي ليا وما يحرمنيش منك أبداً يا أحلى حاجة في حياتي ❤️🥰
                    </p>
                </div>
            </div>

            <p class="text-xs sm:text-sm text-roseGold/80 font-medium pt-4">
                اتعمل بكل حب مخصوص عشان رانيا 💕
            </p>
        </footer>

    </main>

    <script>
        // 1. إنشاء القلوب العائمة في الخلفية بشكل ناعم
        function createFloatingHearts() {
            const container = document.getElementById('hearts-bg');
            const heartSymbols = ['❤️', '💕', '💖', '💗', '🌸', '✨'];
            const totalHearts = 18;

            for (let i = 0; i < totalHearts; i++) {
                const heart = document.createElement('span');
                heart.classList.add('bg-heart');
                heart.textContent = heartSymbols[Math.floor(Math.random() * heartSymbols.length)];
                
                // توزيع عشوائي للمكان والحجم والسرعة
                heart.style.left = Math.random() * 100 + 'vw';
                heart.style.fontSize = (Math.random() * 16 + 14) + 'px';
                heart.style.animationDuration = (Math.random() * 12 + 12) + 's';
                heart.style.animationDelay = (Math.random() * 15) + 's';
                
                container.appendChild(heart);
            }
        }

        // 2. دالة انفجار القلوب الصغيرة عند الضغط (Heart Burst)
        function spawnHeartBurst(x, y, count = 14, spread = 130) {
            const emojis = ['❤️', '💖', '💕', '💗', '🥰', '✨', '🌹'];
            for (let i = 0; i < count; i++) {
                const heart = document.createElement('span');
                heart.classList.add('burst-heart');
                heart.textContent = emojis[Math.floor(Math.random() * emojis.length)];
                
                const angle = Math.random() * Math.PI * 2;
                const distance = Math.random() * spread + 40;
                const tx = Math.cos(angle) * distance + 'px';
                const ty = (Math.sin(angle) * distance - 40) + 'px';
                const rot = (Math.random() * 90 - 45) + 'deg';
                
                heart.style.left = x + 'px';
                heart.style.top = y + 'px';
                heart.style.setProperty('--tx', tx);
                heart.style.setProperty('--ty', ty);
                heart.style.setProperty('--rot', rot);
                heart.style.fontSize = (Math.random() * 14 + 16) + 'px';
                
                document.body.appendChild(heart);
                
                setTimeout(() => {
                    heart.remove();
                }, 1000);
            }
        }

        // 3. تفاعل الظرف (فتح / قفل الرسالة)
        const envelopeWrapper = document.getElementById('envelopeWrapper');
        const envelope = document.getElementById('envelope');
        const envelopeHint = document.getElementById('envelope-hint');

        function toggleEnvelope(e) {
            const isOpen = envelope.classList.toggle('open');
            if (isOpen) {
                envelopeHint.textContent = 'دوسي تاني لو عايزة تقفلي الظرف 💌';
                const rect = envelope.getBoundingClientRect();
                spawnHeartBurst(rect.left + rect.width / 2, rect.top + rect.height / 2, 16, 140);
            } else {
                envelopeHint.textContent = 'دوسي على الظرف عشان تفتحيه وتقري اللي جواه';
            }
        }

        envelopeWrapper.addEventListener('click', toggleEnvelope);
        envelopeWrapper.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' || e.key === ' ') {
                e.preventDefault();
                toggleEnvelope(e);
            }
        });

        // 4. مولد الرسايل الـ 10 بالعامية المصرية
        const romanticMessages = [
            "إنتي مش بس حبيبتي، إنتي صاحبتي وأماني وأحلى حاجة حصلتلي في حياتي كلها ❤️",
            "كل ما بشوف ضحكتك، بحمد ربنا إنك في حياتي وإنك من نصيبي 😊💕",
            "لو سألوني إيه أحلى حاجة في يومي، هقولهم إنك بتكلميني وبتسألي عليا ✨",
            "وعلى قد ما الدنيا كبيرة، قلبي مش شايف فيها غيرك إنتي بس يا رانيا 💖",
            "إنتي العوض الحلو اللي ربنا بعتهولي عشان ينسيني كل حاجة وحشة عدت 🌷",
            "متنسيش أبداً إنك أجمل وأطيب بنت شوفتها في حياتي، وإنك تستاهلي كل الفرح 🌹",
            "بصراحة كده... أنا مهما عدى الوقت لسه بفرح لما يجيلي منك مسدج كإنها أول مرة 🥰",
            "وجودك جنبي بيخليني أحس إني أقدر أعمل أي حاجة في الدنيا وأنا مطمن 💪❤️",
            "يا رب دايماً أكون سبب في ضحكتك وفرحتك زي ما إنتي دايماً سبب في سعادتي 💗",
            "بحبك النهاردة، وبكرة، وكل يوم جاي في عمري أكتر من اللي قبله يا رانيا 💍❤️"
        ];

        let currentMsgIndex = -1;
        const msgElement = document.getElementById('daily-message');
        const msgCounter = document.getElementById('msg-counter');
        const generateBtn = document.getElementById('generate-msg-btn');

        generateBtn.addEventListener('click', (e) => {
            currentMsgIndex = (currentMsgIndex + 1) % romanticMessages.length;
            
            // أنيميشن اختفاء ناعم
            msgElement.classList.add('fade-out');
            
            // إطلاق قلوب من الزرار
            const rect = generateBtn.getBoundingClientRect();
            spawnHeartBurst(rect.left + rect.width / 2, rect.top + rect.height / 2, 12, 110);
            
            setTimeout(() => {
                msgElement.textContent = `"${romanticMessages[currentMsgIndex]}"`;
                msgCounter.textContent = `رسالة ${currentMsgIndex + 1} من ${romanticMessages.length}`;
                msgElement.classList.remove('fade-out');
            }, 300);
        });

        // 5. زرار "أكيد ❤️" مع احتفالية القلوب
        const loveYesBtn = document.getElementById('love-yes-btn');
        const loveResponse = document.getElementById('love-response');

        loveYesBtn.addEventListener('click', () => {
            loveResponse.classList.remove('hidden');
            
            // إطلاق عدة انفجارات من القلوب في الشاشة
            const rect = loveYesBtn.getBoundingClientRect();
            spawnHeartBurst(rect.left + rect.width / 2, rect.top, 26, 220);
            
            setTimeout(() => {
                spawnHeartBurst(window.innerWidth * 0.25, window.innerHeight * 0.5, 18, 180);
                spawnHeartBurst(window.innerWidth * 0.75, window.innerHeight * 0.5, 18, 180);
            }, 220);

            loveYesBtn.textContent = 'بحبك أوي ❤️🥰';
        });

        // تشغيل القلوب الخلفية عند تحميل الصفحة
        window.addEventListener('load', () => {
            createFloatingHearts();
        });
    </script>
</body>
</html>