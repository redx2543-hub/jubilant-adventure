<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>เรียนรู้มาตราตัวสะกดไทยสุดสนุก</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body {
            font-family: 'Kanit', sans-serif;
            background-color: #f0fdfa; /* Light teal background */
            background-image: radial-gradient(#bae6fd 2px, transparent 2px);
            background-size: 30px 30px;
        }
        .tab-content { display: none; animation: fadeIn 0.5s ease-in-out; }
        .tab-content.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        
        .card-hover { transition: all 0.3s ease; }
        .card-hover:hover { transform: translateY(-5px); box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1); }
        
        .btn-bounce { transition: transform 0.2s; }
        .btn-bounce:active { transform: scale(0.95); }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 10px; }
        ::-webkit-scrollbar-track { background: #f1f1f1; border-radius: 10px; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 10px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
    </style>
</head>
<body class="text-slate-800 flex flex-col min-h-screen">

    <!-- Header & Navigation -->
    <header class="bg-white/90 backdrop-blur-md shadow-md sticky top-0 z-50">
        <div class="max-w-6xl mx-auto px-4 py-3 flex flex-col md:flex-row justify-between items-center">
            <div class="flex items-center gap-3 mb-3 md:mb-0 text-rose-500">
                <i class="fa-solid fa-book-open text-3xl"></i>
                <h1 class="text-2xl font-bold">มาตราตัวสะกดแสนสนุก <span class="text-xl">✨</span></h1>
            </div>
            <nav class="flex flex-wrap justify-center gap-2">
                <button onclick="switchTab('home')" class="nav-btn bg-rose-100 hover:bg-rose-200 text-rose-700 px-4 py-2 rounded-full font-medium transition active shadow-sm" data-tab="home"><i class="fa-solid fa-house mr-1"></i> หน้าแรก 🏠</button>
                <button onclick="switchTab('vocab')" class="nav-btn bg-amber-100 hover:bg-amber-200 text-amber-700 px-4 py-2 rounded-full font-medium transition shadow-sm" data-tab="vocab"><i class="fa-solid fa-star mr-1"></i> คำศัพท์ 📖</button>
                <button onclick="switchTab('game')" class="nav-btn bg-emerald-100 hover:bg-emerald-200 text-emerald-700 px-4 py-2 rounded-full font-medium transition shadow-sm" data-tab="game"><i class="fa-solid fa-gamepad mr-1"></i> เกมจับคู่ 🧩</button>
                <button onclick="switchTab('quiz')" class="nav-btn bg-blue-100 hover:bg-blue-200 text-blue-700 px-4 py-2 rounded-full font-medium transition shadow-sm" data-tab="quiz"><i class="fa-solid fa-pencil mr-1"></i> แบบฝึกหัด 📝</button>
            </nav>
        </div>
    </header>

    <!-- Main Content -->
    <main class="flex-grow max-w-6xl mx-auto w-full px-4 py-8">

        <!-- 1. Home Section -->
        <section id="home" class="tab-content active">
            <div class="bg-white rounded-3xl p-8 shadow-xl text-center border-4 border-rose-200">
                <div class="flex justify-center items-center gap-4 mb-6">
                    <h2 class="text-4xl font-bold text-rose-500 drop-shadow-sm">ยินดีต้อนรับน้องๆ คนเก่ง! 🌟🎉</h2>
                    <button onclick="speakText('ยินดีต้อนรับ, น้องๆคนเก่ง!')" class="btn-bounce bg-rose-100 hover:bg-rose-200 text-rose-600 w-12 h-12 rounded-full flex items-center justify-center shadow-sm" title="ฟังเสียงอ่าน">
                        <i class="fa-solid fa-volume-high text-2xl"></i>
                    </button>
                </div>
                <img src="https://api.dicebear.com/7.x/fun-emoji/svg?seed=Kids&backgroundColor=ffdfbf" alt="Cute Mascot" class="w-40 h-40 mx-auto bg-amber-100 rounded-full border-4 border-white shadow-lg mb-6 card-hover">
                
                <div class="relative bg-rose-50 p-6 rounded-2xl border-2 border-rose-100 mb-8 text-left md:text-center">
                    <button onclick="speakText('มาตราตัวสะกด คือ, พยัญชนะที่ผสมอยู่ข้างหลังคำหรือพยางค์. แบ่งออกเป็น 2 ประเภทใหญ่ๆ คือ, แบบไม่มีตัวสะกด, และแบบมีตัวสะกดครับ')" class="absolute top-4 right-4 md:right-6 btn-bounce bg-white text-rose-500 w-10 h-10 rounded-full shadow-sm flex items-center justify-center hover:bg-rose-100 border border-rose-200" title="ฟังเสียงอ่าน">
                        <i class="fa-solid fa-volume-high text-lg"></i>
                    </button>
                    <p class="text-xl leading-relaxed text-slate-700 pt-2 md:pt-0">
                        <strong class="text-rose-600 text-2xl">มาตราตัวสะกด 🔠</strong> คือ พยัญชนะที่ผสมอยู่ข้างหลังคำหรือพยางค์ แบ่งออกเป็น <strong class="text-rose-500 text-2xl">2 ประเภทใหญ่ๆ</strong> คือ แบบไม่มีตัวสะกด และแบบมีตัวสะกดครับ 💡
                    </p>
                </div>

                <!-- Expanded Content Start -->
                <div class="space-y-8 text-left">
                    
                    <!-- 1. แบบไม่มีตัวสะกด -->
                    <div class="bg-red-50 p-6 rounded-2xl border-2 border-red-200 shadow-sm card-hover">
                        <h3 class="text-2xl font-bold text-red-600 mb-4 flex items-center gap-2">🌟 1. แบบไม่มีตัวสะกด</h3>
                        <div class="bg-white p-5 rounded-xl shadow-sm border border-red-100 flex flex-col md:flex-row md:items-center gap-4">
                            <div class="font-bold text-2xl text-red-500 min-w-max flex items-center gap-3">
                                แม่ ก กา 🐔
                                <button onclick="speakText('มาตรา แม่ ก กา. คำที่ไม่มีพยัญชนะเป็นตัวสะกด, ประสมด้วยสระและพยัญชนะต้น. ตัวอย่างคำเช่น, ตา, ปู, ใจ')" class="btn-bounce bg-red-100 hover:bg-red-200 text-red-600 w-10 h-10 rounded-full flex items-center justify-center shadow-sm" title="ฟังเสียงอ่าน">
                                    <i class="fa-solid fa-volume-high text-lg"></i>
                                </button>
                            </div>
                            <div class="flex-grow">
                                <p class="text-slate-700 font-medium mb-2">คำที่ไม่มีพยัญชนะเป็นตัวสะกด ประสมด้วยสระและพยัญชนะต้น</p>
                                <div class="bg-red-100 text-red-700 px-3 py-2 rounded-lg text-sm inline-block font-medium"><strong>ตัวอย่างคำ:</strong> ตา, ปู, ใจ</div>
                            </div>
                        </div>
                    </div>

                    <!-- 2. แบบมีตัวสะกด (แบ่งตามเสียง) -->
                    <div class="bg-blue-50 p-6 rounded-2xl border-2 border-blue-200 shadow-sm">
                        <h3 class="text-2xl font-bold text-blue-600 mb-6 flex items-center gap-2">🔗 2. แบบมีตัวสะกด (แบ่งตามเสียง)</h3>
                        
                        <!-- 2.1 ตรงมาตรา -->
                        <div class="mb-8 bg-white p-5 rounded-2xl border-2 border-emerald-100 shadow-sm">
                            <h4 class="text-xl font-bold text-emerald-700 mb-4 bg-emerald-100 inline-block px-5 py-2 rounded-full border border-emerald-200">🎯 2.1 ตัวสะกดตรงมาตรา (มีตัวสะกดตัวเดียว)</h4>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                                <div class="bg-emerald-50 p-4 rounded-xl border border-emerald-100 card-hover">
                                    <div class="flex items-center justify-between mb-1">
                                        <div class="font-bold text-xl text-emerald-600">แม่ กง 🐘</div>
                                        <button onclick="speakText('มาตรา แม่ กง. ใช้ งอ งู สะกด. ตัวอย่างคำเช่น, ลิง, สอง, กางเกง')" class="btn-bounce bg-emerald-100 hover:bg-emerald-200 text-emerald-600 w-8 h-8 rounded-full flex items-center justify-center shadow-sm" title="ฟังเสียงอ่าน"><i class="fa-solid fa-volume-high"></i></button>
                                    </div>
                                    <p class="text-slate-600 font-medium mb-2">ใช้ <strong>ง</strong> สะกด</p>
                                    <div class="bg-white text-emerald-700 px-3 py-1.5 rounded-lg text-sm border border-emerald-100"><strong>เช่น:</strong> ลิง, สอง, กางเกง</div>
                                </div>
                                <div class="bg-blue-50 p-4 rounded-xl border border-blue-100 card-hover">
                                    <div class="flex items-center justify-between mb-1">
                                        <div class="font-bold text-xl text-blue-600">แม่ กม 🐻</div>
                                        <button onclick="speakText('มาตรา แม่ กม. ใช้ มอ ม้า สะกด. ตัวอย่างคำเช่น, ส้ม, ยิ้ม, สนาม')" class="btn-bounce bg-blue-100 hover:bg-blue-200 text-blue-600 w-8 h-8 rounded-full flex items-center justify-center shadow-sm" title="ฟังเสียงอ่าน"><i class="fa-solid fa-volume-high"></i></button>
                                    </div>
                                    <p class="text-slate-600 font-medium mb-2">ใช้ <strong>ม</strong> สะกด</p>
                                    <div class="bg-white text-blue-700 px-3 py-1.5 rounded-lg text-sm border border-blue-100"><strong>เช่น:</strong> ส้ม, ยิ้ม, สนาม</div>
                                </div>
                                <div class="bg-indigo-50 p-4 rounded-xl border border-indigo-100 card-hover">
                                    <div class="flex items-center justify-between mb-1">
                                        <div class="font-bold text-xl text-indigo-600">แม่ เกย 🐰</div>
                                        <button onclick="speakText('มาตรา แม่ เกย. ใช้ ยอ ยักษ์ สะกด. ตัวอย่างคำเช่น, เนย, สร้อย, กล้วย')" class="btn-bounce bg-indigo-100 hover:bg-indigo-200 text-indigo-600 w-8 h-8 rounded-full flex items-center justify-center shadow-sm" title="ฟังเสียงอ่าน"><i class="fa-solid fa-volume-high"></i></button>
                                    </div>
                                    <p class="text-slate-600 font-medium mb-2">ใช้ <strong>ย</strong> สะกด</p>
                                    <div class="bg-white text-indigo-700 px-3 py-1.5 rounded-lg text-sm border border-indigo-100"><strong>เช่น:</strong> เนย, สร้อย, กล้วย</div>
                                </div>
                                <div class="bg-purple-50 p-4 rounded-xl border border-purple-100 card-hover">
                                    <div class="flex items-center justify-between mb-1">
                                        <div class="font-bold text-xl text-purple-600">แม่ เกอว 🐱</div>
                                        <button onclick="speakText('มาตรา แม่ เกอว. ใช้ วอ แหวน สะกด. ตัวอย่างคำเช่น, แมว, แก้ว, หิว')" class="btn-bounce bg-purple-100 hover:bg-purple-200 text-purple-600 w-8 h-8 rounded-full flex items-center justify-center shadow-sm" title="ฟังเสียงอ่าน"><i class="fa-solid fa-volume-high"></i></button>
                                    </div>
                                    <p class="text-slate-600 font-medium mb-2">ใช้ <strong>ว</strong> สะกด</p>
                                    <div class="bg-white text-purple-700 px-3 py-1.5 rounded-lg text-sm border border-purple-100"><strong>เช่น:</strong> แมว, แก้ว, หิว</div>
                                </div>
                            </div>
                        </div>

                        <!-- 2.2 ไม่ตรงมาตรา -->
                        <div class="bg-white p-5 rounded-2xl border-2 border-amber-100 shadow-sm">
                            <h4 class="text-xl font-bold text-amber-700 mb-4 bg-amber-100 inline-block px-5 py-2 rounded-full border border-amber-200">✨ 2.2 ตัวสะกดไม่ตรงมาตรา (ออกเสียงเหมือนมีตัวสะกดหลัก)</h4>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                                <div class="bg-orange-50 p-4 rounded-xl border border-orange-100 card-hover flex flex-col justify-between">
                                    <div>
                                        <div class="flex items-center justify-between mb-1">
                                            <div class="font-bold text-xl text-orange-600">แม่ กก 🐶</div>
                                            <button onclick="speakText('มาตรา แม่ กก. ออกเสียงเหมือน กอ ไก่ สะกด. ตัวอย่างคำเช่น, นก, เลข, สุนัข')" class="btn-bounce bg-orange-100 hover:bg-orange-200 text-orange-600 w-8 h-8 rounded-full flex items-center justify-center shadow-sm" title="ฟังเสียงอ่าน"><i class="fa-solid fa-volume-high"></i></button>
                                        </div>
                                        <p class="text-slate-700 font-medium text-sm mb-1">ออกเสียงเหมือน <strong>ก</strong> สะกด</p>
                                        <p class="text-slate-500 text-xs mb-3">(ตัวสะกด: ก, ข, ค, ฆ)</p>
                                    </div>
                                    <div class="bg-white text-orange-700 px-3 py-1.5 rounded-lg text-sm border border-orange-100"><strong>เช่น:</strong> นก, เลข, สุนัข</div>
                                </div>
                                <div class="bg-teal-50 p-4 rounded-xl border border-teal-100 card-hover flex flex-col justify-between">
                                    <div>
                                        <div class="flex items-center justify-between mb-1">
                                            <div class="font-bold text-xl text-teal-600">แม่ กด 🦆</div>
                                            <button onclick="speakText('มาตรา แม่ กด. ออกเสียงเหมือน ดอ เด็ก สะกด. ตัวอย่างคำเช่น, มด, ตำรวจ, ก๊าซ')" class="btn-bounce bg-teal-100 hover:bg-teal-200 text-teal-600 w-8 h-8 rounded-full flex items-center justify-center shadow-sm" title="ฟังเสียงอ่าน"><i class="fa-solid fa-volume-high"></i></button>
                                        </div>
                                        <p class="text-slate-700 font-medium text-sm mb-1">ออกเสียงเหมือน <strong>ด</strong> สะกด</p>
                                        <p class="text-slate-500 text-xs mb-3 leading-relaxed">(ตัวสะกด: ด, จ, ช, ซ, ฎ, ฏ, ฐ, ฑ, ฒ, ต, ถ, ท, ธ, ศ, ษ, ส)</p>
                                    </div>
                                    <div class="bg-white text-teal-700 px-3 py-1.5 rounded-lg text-sm border border-teal-100"><strong>เช่น:</strong> มด, ตำรวจ, ก๊าซ</div>
                                </div>
                                <div class="bg-cyan-50 p-4 rounded-xl border border-cyan-100 card-hover flex flex-col justify-between">
                                    <div>
                                        <div class="flex items-center justify-between mb-1">
                                            <div class="font-bold text-xl text-cyan-600">แม่ กน 🐬</div>
                                            <button onclick="speakText('มาตรา แม่ กน. ออกเสียงเหมือน นอ หนู สะกด. ตัวอย่างคำเช่น, บ้าน, วาฬ, เหรียญ')" class="btn-bounce bg-cyan-100 hover:bg-cyan-200 text-cyan-600 w-8 h-8 rounded-full flex items-center justify-center shadow-sm" title="ฟังเสียงอ่าน"><i class="fa-solid fa-volume-high"></i></button>
                                        </div>
                                        <p class="text-slate-700 font-medium text-sm mb-1">ออกเสียงเหมือน <strong>น</strong> สะกด</p>
                                        <p class="text-slate-500 text-xs mb-3">(ตัวสะกด: น, ญ, ณ, ร, ล, ฬ)</p>
                                    </div>
                                    <div class="bg-white text-cyan-700 px-3 py-1.5 rounded-lg text-sm border border-cyan-100"><strong>เช่น:</strong> บ้าน, วาฬ, เหรียญ</div>
                                </div>
                                <div class="bg-rose-50 p-4 rounded-xl border border-rose-100 card-hover flex flex-col justify-between">
                                    <div>
                                        <div class="flex items-center justify-between mb-1">
                                            <div class="font-bold text-xl text-rose-600">แม่ กบ 🐸</div>
                                            <button onclick="speakText('มาตรา แม่ กบ. ออกเสียงเหมือน บอ ใบไม้ สะกด. ตัวอย่างคำเช่น, กบ, รูป, ยีราฟ')" class="btn-bounce bg-rose-100 hover:bg-rose-200 text-rose-600 w-8 h-8 rounded-full flex items-center justify-center shadow-sm" title="ฟังเสียงอ่าน"><i class="fa-solid fa-volume-high"></i></button>
                                        </div>
                                        <p class="text-slate-700 font-medium text-sm mb-1">ออกเสียงเหมือน <strong>บ</strong> สะกด</p>
                                        <p class="text-slate-500 text-xs mb-3">(ตัวสะกด: บ, ป, พ, ฟ, ภ)</p>
                                    </div>
                                    <div class="bg-white text-rose-700 px-3 py-1.5 rounded-lg text-sm border border-rose-100"><strong>เช่น:</strong> กบ, รูป, ยีราฟ</div>
                                </div>
                            </div>
                        </div>

                    </div>
                </div>
                <!-- Expanded Content End -->

            </div>
        </section>

        <!-- 2. Vocabulary Section -->
        <section id="vocab" class="tab-content">
            <div class="text-center mb-8">
                <h2 class="text-3xl font-bold text-amber-500 bg-white inline-block px-8 py-3 rounded-full shadow-md border-2 border-amber-200">เรียนรู้คำศัพท์น่ารักๆ 📚✨</h2>
                <p class="text-gray-600 mt-3 font-medium">กดปุ่มลำโพง 🔊 เพื่อฟังเสียงสะกดคำ (เสียงจะทุ้มลงเพื่อให้น้องๆ ฟังชัดเจน 👧👦)</p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6" id="vocab-container">
                <!-- Cards will be generated by JS -->
            </div>
        </section>

        <!-- 3. Game Section -->
        <section id="game" class="tab-content">
            <div class="bg-white rounded-3xl p-6 md:p-10 shadow-xl border-4 border-emerald-200 max-w-3xl mx-auto text-center">
                <h2 class="text-3xl font-bold text-emerald-500 mb-2">เกมตามล่าหาคำศัพท์ 🕵️‍♂️✨</h2>
                <p class="text-gray-600 mb-6">เลือกคำศัพท์ให้ตรงกับมาตราตัวสะกดที่กำหนดให้ถูกต้องนะ! 🎯</p>
                
                <div class="flex justify-between items-center bg-slate-100 p-4 rounded-2xl mb-6">
                    <div class="text-xl font-bold text-slate-700">ข้อที่: <span id="game-round" class="text-emerald-500">1</span>/5 🏁</div>
                    <div class="text-xl font-bold text-slate-700">คะแนน: <span id="game-score" class="text-amber-500 text-2xl">0</span> 🌟</div>
                </div>

                <div id="game-area" class="py-8">
                    <div class="text-lg text-slate-600 mb-2">หาคำที่อยู่ในมาตรา... 🔍</div>
                    <div id="game-target" class="text-5xl md:text-6xl font-bold text-rose-500 mb-8 drop-shadow-md bg-rose-50 inline-block px-8 py-4 rounded-3xl border-2 border-rose-200">แม่กง 🐘</div>
                    <div id="game-choices" class="grid grid-cols-2 gap-4 mt-6">
                        <!-- Choices injected by JS -->
                    </div>
                </div>

                <div id="game-result" class="hidden py-8">
                    <div class="text-6xl mb-4" id="game-result-icon">🏆🎊</div>
                    <h3 class="text-3xl font-bold text-emerald-600 mb-4">ยอดเยี่ยมมาก! เล่นจบแล้ว 👏</h3>
                    <p class="text-xl mb-6">น้องๆ ได้คะแนน <span id="game-final-score" class="font-bold text-amber-500 text-3xl"></span> ดาว ⭐</p>
                    <button onclick="startGame()" class="btn-bounce bg-emerald-500 hover:bg-emerald-600 text-white text-xl font-bold py-3 px-8 rounded-full shadow-lg">เล่นอีกครั้ง 🔄</button>
                </div>
            </div>
        </section>

        <!-- 4. Quiz Section -->
        <section id="quiz" class="tab-content">
            <div class="bg-white rounded-3xl p-6 md:p-10 shadow-xl border-4 border-blue-200">
                <div class="text-center mb-8">
                    <h2 class="text-3xl font-bold text-blue-500 bg-blue-50 inline-block px-8 py-3 rounded-full">แบบฝึกหัดทบทวนความรู้ 📝🧠</h2>
                    <p class="text-gray-600 mt-2">เลือกคำตอบที่ถูกต้องที่สุดเพียงข้อเดียว 🎯✨</p>
                </div>
                
                <div id="quiz-container" class="space-y-8">
                    <!-- Quiz injected by JS -->
                </div>
                
                <div class="text-center mt-10 border-t-2 border-slate-100 pt-8">
                    <button onclick="submitQuiz()" class="btn-bounce bg-gradient-to-r from-blue-500 to-indigo-500 hover:from-blue-600 hover:to-indigo-600 text-white text-xl font-bold py-4 px-12 rounded-full shadow-lg">
                        ส่งคำตอบและดูคะแนน <i class="fa-solid fa-check-circle ml-2"></i>
                    </button>
                </div>

                <!-- Quiz Result Modal -->
                <div id="quiz-result-modal" class="hidden fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 flex items-center justify-center p-4">
                    <div class="bg-white rounded-3xl p-8 max-w-md w-full text-center shadow-2xl transform scale-100 transition-transform">
                        <div class="text-6xl mb-4">🎊</div>
                        <h3 class="text-3xl font-bold text-blue-600 mb-2">สรุปคะแนน!</h3>
                        <p class="text-lg text-slate-600 mb-6">น้องๆ ทำได้:</p>
                        <div class="text-5xl font-bold text-amber-500 mb-8"><span id="quiz-score-display">0</span> / 10</div>
                        <button onclick="closeQuizModal()" class="w-full bg-slate-200 hover:bg-slate-300 text-slate-800 font-bold py-3 px-6 rounded-xl transition">ปิดหน้าต่าง</button>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-800 text-slate-300 py-8 mt-auto">
        <div class="max-w-6xl mx-auto px-4 text-center">
            <h3 class="text-xl font-bold text-white mb-4"><i class="fa-solid fa-code mr-2"></i> ผู้พัฒนาเว็บไซต์ 👩‍💻👨‍💻</h3>
            <div class="flex flex-wrap justify-center gap-x-6 gap-y-2 text-sm md:text-base bg-slate-700/50 p-4 rounded-2xl inline-flex">
                <span>1.) น.ส. ปวันรัตน์ ยิ่งขจร 🌸</span>
                <span class="hidden md:inline">•</span>
                <span>2.) ธัญญาลักษณ์ สุขวิทย์ 🌼</span>
                <span class="hidden md:inline">•</span>
                <span>3.) นายสิปปนันท์ ยิ่งขจร 👦</span>
                <span class="hidden md:inline">•</span>
                <span>4.) น.ส. ปวันรัตน์ ยิ่งขจร 🌺</span>
                <span class="hidden md:inline">•</span>
                <span>5.) น.ส. พินธุยา เกตุแก้ว 🌻</span>
                <span class="hidden md:inline">•</span>
                <span>6.) น.ส. เพชราภรณ์ เห็มทอง 🌷</span>
            </div>
            <p class="mt-6 text-sm text-slate-500">ออกแบบมาเพื่อการศึกษาเรียนรู้ภาษาไทย สำหรับเด็ก 🎒🏫</p>
        </div>
    </footer>

    <!-- JavaScript Logic -->
    <script>
        // --- DATA ---
        const vocabData = [
            { id: 1, th: "กระดูก", en: "Bone", type: "มาตราแม่กก (สะกดด้วย ก)", spell: "กอ-รอ-อะ-กระ, ดอ-อู-กอ-ดูก, กระดูก", emoji: "🦴", color: "bg-orange-50 border-orange-200 text-orange-600" },
            { id: 2, th: "กระถาง", en: "Pot", type: "มาตราแม่กง (สะกดด้วย ง)", spell: "กอ-รอ-อะ-กระ, ถอ-อา-งอ-ถาง, กระถาง", emoji: "🪴", color: "bg-yellow-50 border-yellow-200 text-yellow-600" },
            { id: 3, th: "กะลา", en: "Coconut shell", type: "มาตราแม่กา (ไม่มีตัวสะกด)", spell: "กอ-อะ-กะ, ลอ-อา-ลา, กะลา", emoji: "🥥", color: "bg-red-50 border-red-200 text-red-600" },
            { id: 4, th: "ต้นเข็ม", en: "Needle flower", type: "แม่กน (ต้น) / แม่กม (เข็ม)", spell: "ตอ-โอะ-นอ-ตน-ไม่โท-ต้น, ขอ-เอะ-มอ-เข็ม, ต้นเข็ม", emoji: "🌺", color: "bg-teal-50 border-teal-200 text-teal-600" },
            { id: 5, th: "ห่าน", en: "Goose", type: "มาตราแม่กน (สะกดด้วย น)", spell: "หอ-อา-นอ-หาน-ไม่เอก-ห่าน", emoji: "🦢", color: "bg-cyan-50 border-cyan-200 text-cyan-600" },
            { id: 6, th: "ชะนี", en: "Gibbon", type: "มาตราแม่กา (ไม่มีตัวสะกด)", spell: "ชอ-อะ-ชะ, นอ-อี-นี, ชะนี", emoji: "🐒", color: "bg-red-50 border-red-200 text-red-600" },
            { id: 7, th: "น้ำอ้อย", en: "Sugarcane juice", type: "แม่กา (น้ำ) / แม่เกย (อ้อย)", spell: "นอ-อำ-นำ-ไม่โท-น้ำ, ออ-ออ-ยอ-ออย-ไม่โท-อ้อย, น้ำอ้อย", emoji: "🥤", color: "bg-indigo-50 border-indigo-200 text-indigo-600" },
            { id: 8, th: "ตะเกียบ", en: "Chopsticks", type: "มาตราแม่กบ (สะกดด้วย บ)", spell: "ตอ-อะ-ตะ, กอ-เอีย-บอ-เกียบ, ตะเกียบ", emoji: "🥢", color: "bg-blue-50 border-blue-200 text-blue-600" },
            { id: 9, th: "ว่าว", en: "Kite", type: "มาตราแม่เกอว (สะกดด้วย ว)", spell: "วอ-อา-วอ-วาว-ไม่เอก-ว่าว", emoji: "🪁", color: "bg-purple-50 border-purple-200 text-purple-600" },
            { id: 10, th: "ข้าวโพด", en: "Corn", type: "แม่เกอว (ข้าว) / แม่กด (โพด)", spell: "ขอ-อา-วอ-ขาว-ไม่โท-ข้าว, พอ-โอ-ดอ-โพด, ข้าวโพด", emoji: "🌽", color: "bg-green-50 border-green-200 text-green-600" }
        ];

        const quizData = [
            { q: 'คำว่า "กางเกง" 👖 มีตัวสะกดอยู่ในมาตราใด และเป็นแบบตรงตามมาตราหรือไม่?', choices: ['ก. แม่กง (ตรงตามมาตรา)', 'ข. แม่เกย (ตรงตามมาตรา)', 'ค. แม่กน (ตรงตามมาตรา)', 'ง. แม่กม (ไม่ตรงตามมาตรา)'], ans: 0 },
            { q: 'ข้อใดเป็นคำในมาตรา "แม่กม" ที่สะกดตรงตามมาตราทุกคำ? 🍊', choices: ['ก. ส้ม, ยิ้ม', 'ข. พัด, กด', 'ค. กวาง, หาง', 'ง. ปาก, รัก'], ans: 0 },
            { q: 'คำว่า "กล้วย" 🍌 สะกดด้วยมาตราใด?', choices: ['ก. แม่กก', 'ข. แม่เกย', 'ค. แม่กน', 'ง. แม่เกอว'], ans: 1 },
            { q: 'คำว่า "แมว" 🐱 และ "หิว" 🤤 อยู่ในมาตราตัวสะกดใด?', choices: ['ก. แม่เกย', 'ข. แม่กง', 'ค. แม่กม', 'ง. แม่เกอว'], ans: 3 },
            { q: 'ข้อใดเป็นคำในมาตรา "แม่กน" ที่สะกดตรงตามมาตรา? 🏠', choices: ['ก. พร', 'ข. กุญแจ', 'ค. วาฬ', 'ง. บ้าน'], ans: 3 },
            { q: 'คำว่า "ความสุข" 💖 คำว่า "สุข" อยู่ในมาตราใด และสะกดแบบใด?', choices: ['ก. แม่กก (ไม่ตรงตามมาตรา)', 'ข. แม่กก (ตรงตามมาตรา)', 'ค. แม่กบ (ไม่ตรงตามมาตรา)', 'ง. แม่กด (ไม่ตรงตามมาตรา)'], ans: 0 },
            { q: 'คำในข้อใดอยู่ในมาตรา "แม่กด" (ไม่ตรงตามมาตรา) ทั้งหมด? 🚓', choices: ['ก. กิน, เรียน', 'ข. เป็ด, มด', 'ค. รถ, ตำรวจ', 'ง. กบ, รูป'], ans: 2 },
            { q: 'คำว่า "รูปภาพ" 🖼️ อยู่ในมาตราตัวสะกดใด?', choices: ['ก. แม่กก', 'ข. แม่กด', 'ค. แม่กน', 'ง. แม่กบ'], ans: 3 },
            { q: 'คำในมาตราแม่กนข้อใดที่สะกดด้วยตัว "ร" (ไม่ตรงตามมาตรา)? 🍲', choices: ['ก. อาหาร', 'ข. บันได', 'ค. สัญญา', 'ง. ของขวัญ'], ans: 0 },
            { q: 'ข้อใดบอกมาตราตัวสะกดของคำว่า "เมฆ" ☁️ ได้ถูกต้อง?', choices: ['ก. แม่กง', 'ข. แม่กก', 'ค. แม่กน', 'ง. แม่กด'], ans: 1 }
        ];

        // --- TAB NAVIGATION ---
        function switchTab(tabId) {
            document.querySelectorAll('.tab-content').forEach(tab => tab.classList.remove('active'));
            document.getElementById(tabId).classList.add('active');
            
            // Update button styles
            document.querySelectorAll('.nav-btn').forEach(btn => {
                if(btn.dataset.tab === tabId) {
                    btn.classList.add('ring-2', 'ring-offset-2');
                } else {
                    btn.classList.remove('ring-2', 'ring-offset-2');
                }
            });
            window.scrollTo(0, 0);
        }

        // --- AUDIO SYSTEM (Web Audio API for Game, SpeechSynthesis for Vocab) ---
        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        
        function playTone(freq, type, duration) {
            if(audioCtx.state === 'suspended') audioCtx.resume();
            const oscillator = audioCtx.createOscillator();
            const gainNode = audioCtx.createGain();
            oscillator.type = type;
            oscillator.frequency.setValueAtTime(freq, audioCtx.currentTime);
            oscillator.connect(gainNode);
            gainNode.connect(audioCtx.destination);
            oscillator.start();
            gainNode.gain.exponentialRampToValueAtTime(0.00001, audioCtx.currentTime + duration);
            oscillator.stop(audioCtx.currentTime + duration);
        }

        function playCorrectSound() {
            playTone(600, 'sine', 0.1);
            setTimeout(() => playTone(800, 'sine', 0.2), 100);
            setTimeout(() => playTone(1000, 'sine', 0.3), 200);
        }

        function playWrongSound() {
            playTone(300, 'sawtooth', 0.2);
            setTimeout(() => playTone(250, 'sawtooth', 0.3), 200);
        }

        function speakText(text) {
            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel(); // หยุดเสียงที่กำลังพูดอยู่
                const utterance = new SpeechSynthesisUtterance(text);
                
                // คืนค่าระดับเสียงให้เป็นธรรมชาติ (1.0) แต่ "ลดความเร็วลง (0.8)" เพื่อให้อ่านช้าและชัดเจนขึ้น
                utterance.pitch = 1.0; 
                utterance.rate = 0.8;  
                utterance.lang = 'th-TH';

                // โหลดเสียงทั้งหมดในระบบ
                const voices = window.speechSynthesis.getVoices();
                // กรองเฉพาะเสียงภาษาไทย
                const thaiVoices = voices.filter(v => v.lang === 'th-TH' || v.lang === 'th_TH' || v.lang.includes('th'));
                
                if (thaiVoices.length > 0) {
                    // เลือกเสียงของ Google ก่อน (มักจะชัดและเป็นธรรมชาติที่สุด)
                    const googleVoice = thaiVoices.find(v => v.name.includes('Google'));
                    if(googleVoice) {
                        utterance.voice = googleVoice;
                    } else {
                        // ถ้าไม่มีให้ใช้เสียงเริ่มต้นของเครื่อง (เช่น Siri บน iOS หรือ Microsoft บน Windows)
                        utterance.voice = thaiVoices[0];
                    }
                }

                window.speechSynthesis.speak(utterance);
            } else {
                alert("เบราว์เซอร์ของคุณไม่รองรับระบบเสียงอ่านครับ");
            }
        }

        function speakVocab(thaiText, spellText, typeText) {
            // ปรับแต่งข้อความก่อนอ่าน เพื่อให้ไหลลื่นและไม่เพี้ยน
            
            // 1. เปลี่ยน - เป็นเครื่องหมายจุด (.) และเว้นวรรค 
            // การใส่จุดจะบังคับให้ AI หยุดประมวลผลและหยุดหายใจทีละพยางค์อย่างเด็ดขาด ป้องกันการอ่านรวบคำ
            let clearSpell = spellText.replace(/-/g, ' . ');
            
            // 2. ตัดข้อความในวงเล็บออกเพื่อไม่ให้อ่านว่า "วงเล็บเปิด...วงเล็บปิด"
            let clearType = typeText.replace(/\s*\(.*?\)\s*/g, '');
            
            // 3. แทรกลูกน้ำหรือจุดในประโยคหลัก เพื่อบังคับไม่ให้ประโยคติดกันเป็นพืด
            const fullText = `คำว่า . ${thaiText} . สะกดว่า . ${clearSpell} . คำนี้อยู่ใน . ${clearType}`;
            
            speakText(fullText);
        }

        // --- RENDER VOCABULARY ---
        function renderVocab() {
            const container = document.getElementById('vocab-container');
            vocabData.forEach(item => {
                const card = document.createElement('div');
                card.className = `card-hover ${item.color} bg-white border-2 rounded-3xl p-6 relative overflow-hidden shadow-md flex flex-col`;
                card.innerHTML = `
                    <div class="absolute -right-4 -top-4 text-8xl opacity-20">${item.emoji}</div>
                    <div class="flex justify-between items-start mb-4 relative z-10">
                        <div class="text-5xl">${item.emoji}</div>
                        <button onclick="speakVocab('${item.th}', '${item.spell}', '${item.type}')" class="btn-bounce bg-white text-rose-500 w-12 h-12 rounded-full shadow-md flex items-center justify-center text-xl hover:bg-rose-50 border border-rose-100" title="ฟังเสียงอ่าน">
                            <i class="fa-solid fa-volume-high"></i>
                        </button>
                    </div>
                    <div class="relative z-10 flex-grow">
                        <h3 class="text-3xl font-bold mb-1">${item.th}</h3>
                        <p class="text-gray-500 text-lg mb-3 font-medium eng-word">${item.en}</p>
                        <div class="bg-white/60 p-3 rounded-xl inline-block border border-black/5">
                            <p class="font-bold text-sm">📌 ${item.type}</p>
                        </div>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        // --- GAME LOGIC ---
        const gameWords = [
            { word: "กระดูก", type: "แม่กก", emoji: "🦴" },
            { word: "กระถาง", type: "แม่กง", emoji: "🪴" },
            { word: "กะลา", type: "แม่กา", emoji: "🥥" },
            { word: "ห่าน", type: "แม่กน", emoji: "🦢" },
            { word: "ตะเกียบ", type: "แม่กบ", emoji: "🥢" },
            { word: "ว่าว", type: "แม่เกอว", emoji: "🪁" },
            { word: "ส้ม", type: "แม่กม", emoji: "🍊" },
            { word: "เป็ด", type: "แม่กด", emoji: "🦆" },
            { word: "ต้นเข็ม", type: "แม่กม", emoji: "🌺" },
            { word: "น้ำอ้อย", type: "แม่เกย", emoji: "🥤" },
            { word: "กางเกง", type: "แม่กง", emoji: "👖" },
            { word: "กล้วย", type: "แม่เกย", emoji: "🍌" },
            { word: "แมว", type: "แม่เกอว", emoji: "🐱" },
            { word: "บ้าน", type: "แม่กน", emoji: "🏠" },
            { word: "รูปภาพ", type: "แม่กบ", emoji: "🖼️" },
            { word: "เมฆ", type: "แม่กก", emoji: "☁️" }
        ];

        let gameRoundsData = [];
        let currentRound = 0;
        let score = 0;
        const totalRounds = 5;

        function shuffle(array) {
            return array.sort(() => Math.random() - 0.5);
        }

        function generateGameRounds() {
            gameRoundsData = [];
            const types = [...new Set(gameWords.map(w => w.type))];
            const selectedTypes = shuffle([...types]).slice(0, totalRounds);

            selectedTypes.forEach(targetType => {
                const correctWords = gameWords.filter(w => w.type === targetType);
                const correctWord = correctWords[Math.floor(Math.random() * correctWords.length)];
                
                const incorrectWords = shuffle(gameWords.filter(w => w.type !== targetType)).slice(0, 3);
                
                gameRoundsData.push({
                    target: targetType,
                    correct: correctWord,
                    options: shuffle([correctWord, ...incorrectWords])
                });
            });
        }

        function startGame() {
            generateGameRounds();
            currentRound = 0;
            score = 0;
            document.getElementById('game-area').classList.remove('hidden');
            document.getElementById('game-result').classList.add('hidden');
            updateGameUI();
        }

        function updateGameUI() {
            document.getElementById('game-round').innerText = currentRound + 1;
            document.getElementById('game-score').innerText = score;
            
            const roundData = gameRoundsData[currentRound];
            
            const typeEmojis = {
                "แม่กา": "🐔", "แม่กก": "🐶", "แม่กง": "🐘", "แม่กด": "🦆",
                "แม่กน": "🐬", "แม่กบ": "🐸", "แม่กม": "🐻", "แม่เกย": "🐰", "แม่เกอว": "🐱"
            };
            
            document.getElementById('game-target').innerText = `${roundData.target} ${typeEmojis[roundData.target] || '✨'}`;
            
            const choicesContainer = document.getElementById('game-choices');
            choicesContainer.innerHTML = '';
            
            roundData.options.forEach(opt => {
                const btn = document.createElement('button');
                btn.className = "btn-bounce relative bg-white border-4 border-slate-200 hover:border-blue-400 text-slate-700 font-bold text-2xl py-6 px-4 rounded-3xl shadow-sm transition flex flex-col items-center justify-center gap-2";
                btn.innerHTML = `<span class="text-5xl mb-2">${opt.emoji}</span><span>${opt.word}</span>`;
                btn.onclick = () => checkGameAnswer(opt.word, roundData.correct.word, btn);
                choicesContainer.appendChild(btn);
            });
        }

        function checkGameAnswer(selectedWord, correctWord, btnElement) {
            const buttons = document.getElementById('game-choices').querySelectorAll('button');
            buttons.forEach(b => b.disabled = true);

            if (selectedWord === correctWord) {
                playCorrectSound();
                score++;
                btnElement.classList.remove('border-slate-200');
                btnElement.classList.add('bg-emerald-100', 'border-emerald-500', 'text-emerald-700');
                btnElement.innerHTML += '<div class="absolute top-3 right-3 text-3xl">✅</div>';
            } else {
                playWrongSound();
                btnElement.classList.remove('border-slate-200');
                btnElement.classList.add('bg-rose-100', 'border-rose-500', 'text-rose-700');
                btnElement.innerHTML += '<div class="absolute top-3 right-3 text-3xl">❌</div>';
                
                buttons.forEach(b => {
                    if(b.innerText.includes(correctWord)) {
                        b.classList.remove('border-slate-200');
                        b.classList.add('bg-emerald-100', 'border-emerald-500', 'text-emerald-700');
                    }
                });
            }
            
            document.getElementById('game-score').innerText = score;

            setTimeout(() => {
                currentRound++;
                if (currentRound < totalRounds) {
                    updateGameUI();
                } else {
                    endGame();
                }
            }, 1800);
        }

        function endGame() {
            document.getElementById('game-area').classList.add('hidden');
            document.getElementById('game-result').classList.remove('hidden');
            document.getElementById('game-final-score').innerText = score;
            document.getElementById('game-round').innerText = totalRounds;
            
            if(score === totalRounds) playCorrectSound(); 
        }

        // --- QUIZ LOGIC ---
        function renderQuiz() {
            const container = document.getElementById('quiz-container');
            quizData.forEach((item, index) => {
                const qBox = document.createElement('div');
                qBox.className = "bg-slate-50 p-6 rounded-2xl border-2 border-slate-100";
                
                let choicesHTML = '';
                item.choices.forEach((choice, cIndex) => {
                    choicesHTML += `
                        <label class="flex items-center space-x-3 p-3 rounded-xl hover:bg-blue-50 cursor-pointer transition border border-transparent hover:border-blue-200 group">
                            <input type="radio" name="q${index}" value="${cIndex}" class="form-radio h-5 w-5 text-blue-600 focus:ring-blue-500 cursor-pointer">
                            <span class="text-slate-700 text-lg group-hover:text-blue-700">${choice}</span>
                        </label>
                    `;
                });

                qBox.innerHTML = `
                    <h3 class="text-xl font-bold text-slate-800 mb-4"><span class="bg-blue-200 text-blue-800 rounded-full w-8 h-8 inline-flex items-center justify-center mr-2">${index + 1}</span> ${item.q}</h3>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-2 pl-2 md:pl-10">
                        ${choicesHTML}
                    </div>
                `;
                container.appendChild(qBox);
            });
        }

        function submitQuiz() {
            let quizScore = 0;
            let allAnswered = true;

            quizData.forEach((item, index) => {
                const selected = document.querySelector(`input[name="q${index}"]:checked`);
                if (selected) {
                    if (parseInt(selected.value) === item.ans) {
                        quizScore++;
                    }
                } else {
                    allAnswered = false;
                }
            });

            if (!allAnswered) {
                alert("น้องๆ อย่าลืมตอบให้ครบทุกข้อนะจ๊ะ! 📝");
                return;
            }

            document.getElementById('quiz-score-display').innerText = quizScore;
            document.getElementById('quiz-result-modal').classList.remove('hidden');
            playCorrectSound();
            window.scrollTo(0, 0);
        }

        function closeQuizModal() {
            document.getElementById('quiz-result-modal').classList.add('hidden');
            // Reset form
            const radios = document.querySelectorAll('input[type="radio"]');
            radios.forEach(radio => radio.checked = false);
        }

        // --- INITIALIZE ---
        window.onload = () => {
            renderVocab();
            renderQuiz();
            startGame(); // Init game state
            switchTab('home'); // Ensure home is active
        };

    </script>
</body>
</html>
