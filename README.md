<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Тренажер сборки позиций меню</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
            padding-bottom: env(safe-area-inset-bottom);
        }
        /* Оптимизация высоты и отступов под вертикальный экран телефона 9:16 */
        @media (max-width: 640px) {
            .mobile-compact-card {
                padding: 0.875rem !important;
                border-radius: 1.25rem !important;
            }
            .mobile-stack-scroll {
                max-height: 23vh;
                overflow-y: auto;
            }
        }
        @keyframes popIn {
            0% { transform: scale(0.9); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-6px); }
            40%, 80% { transform: translateX(6px); }
        }
        .animate-pop {
            animation: popIn 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }
        .animate-shake {
            animation: shake 0.4s ease-in-out;
        }
        /* Кастомный скроллбар для мобильных и десктопов */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 3px;
        }
        /* Переопределение цветов для темной темы */
        body.dark-theme {
            background-color: #121714;
            color: #f3f4f6;
        }
        body.dark-theme .bg-white {
            background-color: #1c2420 !important;
            border-color: #2d3832 !important;
        }
        body.dark-theme .bg-\[\#F7F4F0\] {
            background-color: #151c18 !important;
            border-color: #2d3832 !important;
        }
        body.dark-theme .bg-stone-100 {
            background-color: #26302b !important;
            border-color: #37453e !important;
        }
        body.dark-theme .text-stone-900,
        body.dark-theme .text-stone-800 {
            color: #f3f4f6 !important;
        }
        body.dark-theme .text-stone-700,
        body.dark-theme .text-stone-600 {
            color: #cbd5e1 !important;
        }
        body.dark-theme .text-stone-500,
        body.dark-theme .text-stone-400 {
            color: #94a3b8 !important;
        }
        body.dark-theme .border-stone-200,
        body.dark-theme .border-stone-200\/80,
        body.dark-theme .border-stone-300 {
            border-color: #2d3832 !important;
        }
        body.dark-theme .hover\:bg-stone-50:hover {
            background-color: #242e29 !important;
        }
        body.dark-theme .bg-white\/95 {
            background-color: rgba(28, 36, 32, 0.95) !important;
            color: #f3f4f6 !important;
        }
    </style>
</head>
<body class="min-h-[100dvh] flex flex-col text-stone-900 bg-[#F7F4F0] transition-colors duration-200 overflow-x-hidden">

    <!-- Верхняя панель навигации и статистики -->
    <header class="bg-[#1C4D2B] text-white shadow-md sticky top-0 z-20 border-b-4 border-[#E84E0F]" style="padding-top: env(safe-area-inset-top);">
        <div class="max-w-md mx-auto px-3 py-2 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2.5 min-w-0">
                <div class="w-9 h-9 rounded-xl bg-[#E84E0F] flex items-center justify-center text-white font-extrabold text-lg shadow-sm shrink-0">
                    🍔
                </div>
                <div class="truncate">
                    <h1 class="font-extrabold text-sm sm:text-base leading-tight tracking-tight text-white truncate">Вкусно — и точка</h1>
                    <p class="text-[11px] text-emerald-200 font-medium truncate">Тренажер кухни</p>
                </div>
            </div>

            <!-- Правая панель: счетчик очков и переключатель темы -->
            <div class="flex items-center gap-1.5 shrink-0">
                <!-- Счетчик очков -->
                <div id="stats-bar" class="hidden flex items-center gap-1 text-xs sm:text-sm font-bold">
                    <div class="flex items-center gap-1 text-emerald-950 bg-emerald-100 px-2 py-1 rounded-lg shadow-2xs">
                        <span>✓</span>
                        <span id="score-correct">0</span>
                    </div>
                    <div class="flex items-center gap-1 text-rose-950 bg-rose-100 px-2 py-1 rounded-lg shadow-2xs">
                        <span>✕</span>
                        <span id="score-wrong">0</span>
                    </div>
                    <button onclick="showMenu()" class="text-white/90 hover:text-white p-1.5 rounded-lg hover:bg-white/10 transition" title="В меню">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M4 6h16M4 12h16M4 18h16"></path></svg>
                    </button>
                </div>

                <!-- Кнопка переключения светлой / темной темы -->
                <button id="theme-toggle-btn" onclick="toggleTheme()" class="p-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-white transition flex items-center justify-center text-base" title="Переключить тему">
                    🌙
                </button>
            </div>
        </div>

        <!-- Вкладки навигации между тренажерами -->
        <div class="bg-[#153c21] px-3 py-1.5 border-t border-white/10">
            <div class="max-w-md mx-auto grid grid-cols-3 gap-1.5">
                <button id="tab-assembly" onclick="switchMode('assembly')" class="py-1.5 px-2 rounded-xl text-xs font-extrabold transition flex items-center justify-center gap-1 bg-[#E84E0F] text-white shadow-sm">
                    <span>🍔</span>
                    <span>Сборка</span>
                </button>
                <button id="tab-uhc" onclick="switchMode('uhc')" class="py-1.5 px-2 rounded-xl text-xs font-extrabold transition flex items-center justify-center gap-1 text-emerald-100 hover:bg-white/10">
                    <span>📥</span>
                    <span>Лотки UHC</span>
                </button>
                <button id="tab-timers" onclick="switchMode('timers')" class="py-1.5 px-2 rounded-xl text-xs font-extrabold transition flex items-center justify-center gap-1 text-emerald-100 hover:bg-white/10">
                    <span>⏱️</span>
                    <span>Таймеры</span>
                </button>
            </div>
        </div>
    </header>

    <!-- Основной контейнер (адаптирован под 9:16 мобильный портрет) -->
    <main class="flex-1 max-w-md w-full mx-auto px-3 py-3 flex flex-col justify-between">

        <!-- ========================================================= -->
        <!-- РЕЖИМ 1: СБОРКА ПО СЛОЯМ -->
        <!-- ========================================================= -->
        <div id="mode-assembly-wrapper" class="flex-1 flex flex-col">
            <!-- ЭКРАН 1: Стартовое меню и выбор уровней -->
            <div id="start-screen" class="bg-white rounded-3xl shadow-md border border-stone-200/80 p-4 sm:p-6 animate-pop my-auto">
                <div class="text-center mb-4">
                    <span class="inline-block px-3 py-0.5 bg-[#1C4D2B]/10 text-[#1C4D2B] rounded-full text-[11px] font-extrabold uppercase tracking-wider mb-1.5">Стандарты кухни</span>
                    <h2 class="text-xl sm:text-2xl font-extrabold text-stone-900 mb-1">Тренировка сборки по слоям</h2>
                    <p class="text-stone-600 text-xs sm:text-sm leading-snug">
                        Выбирайте ингредиенты строго по порядку сборки. Роллы всегда собираются снизу вверх!
                    </p>
                </div>

                <!-- Выбор уровней сложности -->
                <div class="mb-4">
                    <div class="flex items-center justify-between mb-2">
                        <label class="text-xs font-extrabold text-stone-800 uppercase tracking-wide">Уровни сложности:</label>
                        <button onclick="toggleAllLevels()" class="text-xs font-bold text-[#E84E0F] hover:underline">Все / Сброс</button>
                    </div>
                    <div class="grid grid-cols-1 gap-2" id="levels-container">
                        <!-- Чекбоксы уровней генерируются через JS -->
                    </div>
                </div>

                <!-- Направление сборки -->
                <div class="mb-5 bg-[#F7F4F0] p-3 rounded-2xl border border-stone-200">
                    <div class="text-xs font-extrabold text-stone-800 mb-2 uppercase tracking-wide">Направление сборки (бургеры):</div>
                    <div class="grid grid-cols-2 gap-2">
                        <button id="dir-top-btn" onclick="setBuildDirection('top')" class="p-2.5 rounded-xl border-2 text-left transition flex items-center justify-between bg-[#1C4D2B] border-[#1C4D2B] text-white shadow-sm">
                            <div>
                                <div class="text-xs font-extrabold leading-tight">С верхушки</div>
                                <div class="text-[10px] opacity-85 mt-0.5">Сверху вниз ⬇️</div>
                            </div>
                        </button>
                        <button id="dir-bottom-btn" onclick="setBuildDirection('bottom')" class="p-2.5 rounded-xl border-2 text-left transition flex items-center justify-between bg-white border-stone-200 text-stone-700 hover:bg-stone-50">
                            <div>
                                <div class="text-xs font-extrabold leading-tight">С пенька</div>
                                <div class="text-[10px] opacity-75 mt-0.5">Снизу вверх ⬆️</div>
                            </div>
                        </button>
                    </div>
                </div>

                <!-- Кнопка Играть -->
                <button onclick="startGame()" class="w-full py-3.5 px-6 bg-[#E84E0F] hover:bg-[#d1430a] active:bg-[#b83907] text-white font-extrabold text-base rounded-2xl shadow-md transition transform active:scale-[0.98] flex items-center justify-center gap-2">
                    <span>▶</span>
                    <span>ИГРАТЬ</span>
                </button>
            </div>

            <!-- ЭКРАН 2: Игровой процесс (компактный стек под 9:16) -->
            <div id="game-screen" class="hidden flex-1 flex-col justify-between gap-2.5">
                
                <!-- Верхний блок: Карточка позиции + Собранные слои -->
                <div class="flex flex-col gap-2.5">
                    <!-- Карточка текущей позиции -->
                    <div class="bg-white rounded-2xl shadow-sm border border-stone-200/80 p-3.5 relative overflow-hidden">
                        <div class="flex items-center justify-between gap-1.5 mb-1">
                            <div class="flex items-center gap-1.5 flex-wrap">
                                <span id="item-level-badge" class="px-2 py-0.5 bg-[#1C4D2B] text-white rounded-md text-[11px] font-bold">Уровень 2</span>
                                <span id="roll-force-badge" class="hidden px-2 py-0.5 bg-amber-100 text-amber-900 rounded-md text-[11px] font-bold">🌯 Снизу вверх</span>
                            </div>
                            <span id="item-progress-text" class="text-[11px] font-extrabold text-[#E84E0F] bg-[#E84E0F]/10 px-2.5 py-0.5 rounded-md shrink-0">Слой 0 из 5</span>
                        </div>
                        
                        <h2 id="item-title" class="text-xl font-extrabold text-stone-900 leading-tight">Чизбургер</h2>
                        <p id="item-hint" class="text-xs text-stone-500 mt-0.5 font-medium leading-snug">Собирайте по порядку</p>

                        <!-- Прогресс-бар сборки -->
                        <div class="w-full bg-stone-100 h-2 rounded-full mt-2.5 overflow-hidden">
                            <div id="progress-bar" class="bg-[#1C4D2B] h-full transition-all duration-300 w-0"></div>
                        </div>
                    </div>

                    <!-- Область собранных слоев (визуальный стек со скроллом на высоких бургерах) -->
                    <div class="bg-white rounded-2xl shadow-sm border border-stone-200/80 p-3">
                        <div class="text-[11px] font-extrabold uppercase tracking-wider text-stone-400 mb-2 flex justify-between items-center">
                            <span id="stack-direction-label" class="truncate">Собранные слои:</span>
                            <span id="step-indicator" class="text-[#1C4D2B] shrink-0 ml-1">1-й слой</span>
                        </div>
                        
                        <div id="assembled-stack" class="min-h-[54px] mobile-stack-scroll flex flex-col gap-1.5 p-2 bg-[#F7F4F0] rounded-xl border border-dashed border-stone-300 justify-center">
                            <div id="empty-stack-placeholder" class="text-center text-xs text-stone-400 py-1.5 font-medium">
                                Нажимайте на ингредиенты снизу по очереди
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Плашка уведомления (Верно / Не верно) -->
                <div id="feedback-banner" class="hidden rounded-2xl p-4 text-center shadow-md animate-pop border-2 my-auto">
                    <div id="feedback-icon" class="text-3xl mb-1">✅</div>
                    <h3 id="feedback-title" class="text-xl font-extrabold mb-1">ВЕРНО!</h3>
                    <p id="feedback-desc" class="text-xs sm:text-sm font-medium opacity-90 mb-2.5">Позиция собрана идеально.</p>
                    
                    <!-- Показ правильного порядка при ошибке -->
                    <div id="correct-recipe-box" class="hidden text-left bg-white/95 text-stone-800 p-3 rounded-xl text-xs mb-2.5 border border-rose-200 shadow-2xs max-h-[34vh] overflow-y-auto">
                        <div id="correct-recipe-header" class="font-extrabold text-rose-700 mb-1.5">Правильный порядок сборки:</div>
                        <ol id="correct-recipe-list" class="list-decimal list-inside space-y-1 font-semibold"></ol>
                    </div>

                    <div class="text-xs font-bold opacity-75">Следующая позиция через <span id="next-timer">2</span> сек...</div>
                </div>

                <!-- Кнопки выбора ингредиентов (в нижней зоне под большой палец) -->
                <div id="options-container" class="bg-white rounded-2xl shadow-sm border border-stone-200/80 p-3">
                    <div class="text-[11px] font-extrabold uppercase tracking-wider text-stone-400 mb-2">
                        Выберите следующий слой:
                    </div>
                    <div id="ingredients-grid" class="grid grid-cols-1 gap-1.5">
                        <!-- Кнопки ингредиентов генерируются через JS -->
                    </div>
                </div>

            </div>
        </div>

        <!-- ========================================================= -->
        <!-- РЕЖИМ 2: ТРЕНАЖЕР ПО ЛОТКАМ UHC И ФРИТЮРУ -->
        <!-- ========================================================= -->
        <div id="mode-uhc-wrapper" class="hidden flex-1 flex-col">
            <!-- Стартовый экран Лотков UHC -->
            <div id="uhc-start-screen" class="bg-white rounded-3xl shadow-md border border-stone-200/80 p-4 sm:p-6 animate-pop my-auto">
                <div class="text-center mb-4">
                    <span class="inline-block px-3 py-0.5 bg-[#1C4D2B]/10 text-[#1C4D2B] rounded-full text-[11px] font-extrabold uppercase tracking-wider mb-1.5">Тепловое хранение</span>
                    <h2 class="text-xl sm:text-2xl font-extrabold text-stone-900 mb-1">Лотки UHC и количество</h2>
                    <p class="text-stone-600 text-xs sm:text-sm leading-snug">
                        Проверка цвета лотков, максимального количества штук и таймеров хранения в шкафу UHC.
                    </p>
                </div>

                <div class="bg-[#F7F4F0] p-3.5 rounded-2xl border border-stone-200 mb-4 text-xs text-stone-700 space-y-1.5">
                    <div class="font-extrabold text-stone-900">В вопросах без повторений:</div>
                    <div>• Цвет и тип лотка (вставка, клипса)</div>
                    <div>• Максимум штук в лотке и стопке</div>
                    <div>• Срок хранения в UHC (10, 15, 20 мин) и пирожки (90 мин)</div>
                </div>

                <div class="flex flex-col gap-2.5">
                    <button onclick="startUhcGame()" class="w-full py-3.5 px-6 bg-[#E84E0F] hover:bg-[#d1430a] text-white font-extrabold text-base rounded-2xl shadow-md transition flex items-center justify-center gap-2">
                        <span>▶</span>
                        <span>ИГРАТЬ (ЛОТКИ UHC)</span>
                    </button>
                    <button onclick="toggleUhcCheatSheet()" class="w-full py-3 px-4 bg-[#1C4D2B]/10 hover:bg-[#1C4D2B]/20 text-[#1C4D2B] font-extrabold text-xs rounded-2xl transition flex items-center justify-center gap-1.5">
                        <span>📋</span>
                        <span>Открыть шпаргалку</span>
                    </button>
                </div>

                <!-- Шпаргалка по лоткам -->
                <div id="uhc-cheatsheet" class="hidden mt-4 pt-4 border-t border-stone-200">
                    <h3 class="font-extrabold text-stone-900 mb-2 text-sm">Таблица стандартов UHC:</h3>
                    <div id="uhc-cheatsheet-list" class="grid grid-cols-1 gap-2 text-xs max-h-[45vh] overflow-y-auto pr-1"></div>
                </div>
            </div>

            <!-- Игровой экран Лотков UHC -->
            <div id="uhc-game-screen" class="hidden flex-1 flex-col justify-between gap-3">
                <div class="bg-white rounded-2xl shadow-sm border border-stone-200/80 p-4">
                    <div class="flex items-center justify-between gap-1.5 mb-2">
                        <span id="uhc-q-type" class="px-2.5 py-0.5 bg-[#1C4D2B] text-white rounded-md text-[11px] font-bold">Какой лоток?</span>
                        <span class="text-[11px] font-extrabold text-[#E84E0F] bg-[#E84E0F]/10 px-2.5 py-0.5 rounded-md">UHC</span>
                    </div>

                    <div class="flex items-center gap-3 mt-2">
                        <div id="uhc-product-emoji" class="w-12 h-12 rounded-xl bg-[#F7F4F0] border border-stone-200 flex items-center justify-center text-2xl shrink-0">
                            🥩
                        </div>
                        <div>
                            <h2 id="uhc-product-name" class="text-xl font-extrabold text-stone-900 leading-tight">Котлета 10:1</h2>
                            <p id="uhc-question-text" class="text-xs font-bold text-stone-600 mt-0.5">Выберите подходящий лоток в UHC:</p>
                        </div>
                    </div>
                </div>

                <!-- Уведомление Верно / Не верно для UHC -->
                <div id="uhc-feedback-banner" class="hidden rounded-2xl p-4 text-center shadow-md animate-pop border-2 my-auto">
                    <div id="uhc-feedback-icon" class="text-3xl mb-1">✅</div>
                    <h3 id="uhc-feedback-title" class="text-xl font-extrabold mb-1">ВЕРНО!</h3>
                    <p id="uhc-feedback-desc" class="text-xs sm:text-sm font-medium opacity-90 mb-2.5"></p>
                    <div id="uhc-full-card" class="text-left bg-white/95 text-stone-800 p-3 rounded-xl text-xs mb-2.5 border border-stone-200 space-y-1 font-semibold"></div>
                    <div class="text-xs font-bold opacity-75">Следующий вопрос через <span id="uhc-next-timer">2</span> сек...</div>
                </div>

                <!-- Варианты ответа UHC -->
                <div id="uhc-options-container" class="bg-white rounded-2xl shadow-sm border border-stone-200/80 p-3">
                    <div class="text-[11px] font-extrabold uppercase tracking-wider text-stone-400 mb-2">
                        Выберите правильный вариант:
                    </div>
                    <div id="uhc-options-grid" class="grid grid-cols-1 gap-2"></div>
                </div>
            </div>
        </div>

        <!-- ========================================================= -->
        <!-- РЕЖИМ 3: ТРЕНАЖЕР ПО ТАЙМЕРАМ И ХРАНЕНИЮ -->
        <!-- ========================================================= -->
        <div id="mode-timers-wrapper" class="hidden flex-1 flex-col">
            <!-- Стартовый экран Таймеров -->
            <div id="timers-start-screen" class="bg-white rounded-3xl shadow-md border border-stone-200/80 p-4 sm:p-6 animate-pop my-auto">
                <div class="text-center mb-4">
                    <span class="inline-block px-3 py-0.5 bg-[#1C4D2B]/10 text-[#1C4D2B] rounded-full text-[11px] font-extrabold uppercase tracking-wider mb-1.5">Маркировка и сроки</span>
                    <h2 class="text-xl sm:text-2xl font-extrabold text-stone-900 mb-1">Тренажер по таймерам</h2>
                    <p class="text-stone-600 text-xs sm:text-sm leading-snug">
                        Сроки годности на столе, под столом в холодильнике, в дозаторах, бутылках и пакетах (25 позиций без повторений).
                    </p>
                </div>

                <div class="flex flex-col gap-2.5">
                    <button onclick="startTimersGame()" class="w-full py-3.5 px-6 bg-[#E84E0F] hover:bg-[#d1430a] text-white font-extrabold text-base rounded-2xl shadow-md transition flex items-center justify-center gap-2">
                        <span>▶</span>
                        <span>ИГРАТЬ (ТАЙМЕРЫ)</span>
                    </button>
                    <button onclick="toggleTimersCheatSheet()" class="w-full py-3 px-4 bg-[#1C4D2B]/10 hover:bg-[#1C4D2B]/20 text-[#1C4D2B] font-extrabold text-xs rounded-2xl transition flex items-center justify-center gap-1.5">
                        <span>📋</span>
                        <span>Открыть шпаргалку</span>
                    </button>
                </div>

                <!-- Шпаргалка по таймерам -->
                <div id="timers-cheatsheet" class="hidden mt-4 pt-4 border-t border-stone-200">
                    <h3 class="font-extrabold text-stone-900 mb-2 text-sm">Все сроки хранения:</h3>
                    <div id="timers-cheatsheet-list" class="grid grid-cols-1 gap-1.5 text-xs max-h-[45vh] overflow-y-auto pr-1"></div>
                </div>
            </div>

            <!-- Игровой экран Таймеров -->
            <div id="timers-game-screen" class="hidden flex-1 flex-col justify-between gap-3">
                <div class="bg-white rounded-2xl shadow-sm border border-stone-200/80 p-4">
                    <div class="flex items-center justify-between gap-1.5 mb-2">
                        <span id="timer-location-badge" class="px-2.5 py-0.5 bg-[#1C4D2B] text-white rounded-md text-[11px] font-bold">На столе</span>
                        <span class="text-[11px] font-extrabold text-[#E84E0F] bg-[#E84E0F]/10 px-2.5 py-0.5 rounded-md shrink-0">Таймер</span>
                    </div>

                    <div class="flex items-center gap-3 mt-2">
                        <div id="timer-product-emoji" class="w-12 h-12 rounded-xl bg-[#F7F4F0] border border-stone-200 flex items-center justify-center text-2xl shrink-0">
                            🥬
                        </div>
                        <div>
                            <h2 id="timer-product-name" class="text-xl font-extrabold text-stone-900 leading-tight">Салат крупный</h2>
                            <p id="timer-question-text" class="text-xs font-bold text-stone-600 mt-0.5">Сколько хранится на столе?</p>
                        </div>
                    </div>
                </div>

                <!-- Уведомление Верно / Не верно для Таймеров -->
                <div id="timer-feedback-banner" class="hidden rounded-2xl p-4 text-center shadow-md animate-pop border-2 my-auto">
                    <div id="timer-feedback-icon" class="text-3xl mb-1">✅</div>
                    <h3 id="timer-feedback-title" class="text-xl font-extrabold mb-1">ВЕРНО!</h3>
                    <p id="timer-feedback-desc" class="text-xs sm:text-sm font-medium opacity-90 mb-2.5"></p>
                    <div class="text-xs font-bold opacity-75">Следующий продукт через <span id="timer-next-timer">2</span> сек...</div>
                </div>

                <!-- Варианты ответа Таймеров -->
                <div id="timer-options-container" class="bg-white rounded-2xl shadow-sm border border-stone-200/80 p-3">
                    <div class="text-[11px] font-extrabold uppercase tracking-wider text-stone-400 mb-2">
                        Выберите правильный таймер:
                    </div>
                    <div id="timer-options-grid" class="grid grid-cols-2 gap-2"></div>
                </div>
            </div>
        </div>

        <!-- ========================================================= -->
        <!-- ЭКРАН ЗАВЕРШЕНИЯ ИГРЫ И РАБОТЫ НАД ОШИБКАМИ (ОБЩИЙ) -->
        <!-- ========================================================= -->
        <div id="summary-screen" class="hidden bg-white rounded-3xl shadow-md border border-stone-200/80 p-4 sm:p-6 animate-pop my-auto">
            <div class="text-center mb-4">
                <div id="summary-icon" class="text-4xl mb-1">🏆</div>
                <span class="inline-block px-3 py-0.5 bg-[#1C4D2B]/10 text-[#1C4D2B] rounded-full text-[11px] font-extrabold uppercase tracking-wider mb-1">Тренировка завершена</span>
                <h2 id="summary-title" class="text-xl sm:text-2xl font-extrabold text-stone-900 mb-0.5">Отличный результат!</h2>
                <p id="summary-subtitle" class="text-stone-600 text-xs sm:text-sm">Вы прошли все позиции без повторений.</p>
            </div>

            <!-- Итоговая статистика -->
            <div class="grid grid-cols-2 gap-2.5 mb-4">
                <div class="p-3 rounded-2xl bg-emerald-50 border border-emerald-200 text-center">
                    <div class="text-2xl font-extrabold text-emerald-700" id="summary-correct-count">0</div>
                    <div class="text-[11px] font-bold text-emerald-900 uppercase">Верно</div>
                </div>
                <div class="p-3 rounded-2xl bg-rose-50 border border-rose-200 text-center">
                    <div class="text-2xl font-extrabold text-rose-700" id="summary-wrong-count">0</div>
                    <div class="text-[11px] font-bold text-rose-900 uppercase">Ошибок</div>
                </div>
            </div>

            <!-- Список ошибок -->
            <div id="summary-mistakes-wrapper" class="mb-4">
                <h3 class="text-xs font-extrabold text-stone-800 uppercase tracking-wider mb-2 flex items-center gap-1.5">
                    <span>⚠️</span>
                    <span>Где были ошибки:</span>
                </h3>
                <div id="summary-mistakes-list" class="space-y-2.5 max-h-[34vh] overflow-y-auto pr-1"></div>
            </div>

            <!-- Сообщение при 100% прохождении -->
            <div id="summary-perfect-box" class="hidden p-4 rounded-2xl bg-[#F7F4F0] border border-stone-200 text-center mb-4">
                <div class="text-sm font-extrabold text-[#1C4D2B]">Ни одной ошибки! 🌟</div>
                <div class="text-xs text-stone-600 mt-0.5">Вы безупречно знаете стандарты этого раздела.</div>
            </div>

            <!-- Кнопки управления -->
            <div class="flex flex-col gap-2">
                <button id="retry-mistakes-btn" onclick="retryMistakes()" class="hidden w-full py-3.5 px-4 bg-[#E84E0F] hover:bg-[#d1430a] text-white font-extrabold text-sm rounded-2xl shadow-md transition flex items-center justify-center gap-2">
                    <span>🔁</span>
                    <span>Повторить только ошибки</span>
                </button>
                <div class="grid grid-cols-2 gap-2">
                    <button onclick="restartCurrentMode()" class="py-3 px-4 bg-[#1C4D2B] hover:bg-[#153c21] text-white font-extrabold text-xs sm:text-sm rounded-2xl shadow-sm transition flex items-center justify-center gap-1.5">
                        <span>▶</span>
                        <span>Заново</span>
                    </button>
                    <button onclick="showMenu()" class="py-3 px-4 bg-stone-100 hover:bg-stone-200 text-stone-800 font-extrabold text-xs sm:text-sm rounded-2xl transition flex items-center justify-center">
                        В меню
                    </button>
                </div>
            </div>
        </div>

    </main>

    <script>
        // Функция подбора наглядного эмодзи для ингредиента
        function getIngredientEmoji(text) {
            const lower = text.toLowerCase();
            if (lower.includes('верхушка')) return '🍔';
            if (lower.includes('пенек')) return '🥯';
            if (lower.includes('серединка')) return '🍞';
            if (lower.includes('тортилья')) return '🫓';
            if (lower.includes('мясо') || lower.includes('котлета') || lower.includes('грудка')) return '🥩';
            if (lower.includes('рыбное филе')) return '🐟';
            if (lower.includes('сыр')) return '🧀';
            if (lower.includes('салат')) return '🥬';
            if (lower.includes('огурц')) return '🥒';
            if (lower.includes('помидор') || lower.includes('черри')) return '🍅';
            if (lower.includes('лук')) return '🧅';
            if (lower.includes('бекон')) return '🥓';
            if (lower.includes('кетчуп')) return '🍅';
            if (lower.includes('горчица')) return '🟡';
            if (lower.includes('соус') || lower.includes('тар-тар')) return '🥣';
            if (lower.includes('наггетс')) return '🍗';
            if (lower.includes('стрипс')) return '🍗';
            if (lower.includes('крылышк')) return '🍖';
            if (lower.includes('картофель')) return '🍟';
            if (lower.includes('маслин')) return '🫒';
            if (lower.includes('креветк')) return '🦐';
            return '🔸';
        }

        // Полная база технологических карт из PDF-пособия (24 позиции по 5 уровням)
        // Одинаковые слои (например, котлеты или сыр в одном бургере) унифицированы без подписей "верхнее/нижнее"
        const MENU_ITEMS = [
            // УРОВЕНЬ 1: Боксы и салаты
            {
                id: 'snack-box',
                level: 1,
                name: 'Снэк Бокс',
                hint: 'Единственный бокс с картофелем фри',
                layers: [
                    'Наггетсы — 3 шт.',
                    'Стрипсы — 2 шт.',
                    'Картофель фри / Гранд Фри мал. — 1 порция'
                ]
            },
            {
                id: 'medium-box',
                level: 1,
                name: 'Средний Бокс',
                hint: 'Формула 2 + 2 + 2 без картофеля',
                layers: [
                    'Наггетсы — 2 шт.',
                    'Стрипсы — 2 шт.',
                    'Куриные крылышки — 2 шт.'
                ]
            },
            {
                id: 'big-box',
                level: 1,
                name: 'Большой Бокс',
                hint: 'Формула 4 + 4 + 4 без картофеля',
                layers: [
                    'Наггетсы — 4 шт.',
                    'Стрипсы — 4 шт.',
                    'Куриные крылышки — 4 шт.'
                ]
            },
            {
                id: 'mega-box',
                level: 1,
                name: 'Мега Бокс',
                hint: 'Состоит из двух Больших Боксов',
                layers: [
                    'Наггетсы — 8 шт. (2×4)',
                    'Стрипсы — 8 шт. (2×4)',
                    'Куриные крылышки — 8 шт. (2×4)'
                ]
            },
            {
                id: 'salad-veg',
                level: 1,
                name: 'Салат Овощной',
                hint: 'База 50 г салата + 2 Черри + маслины',
                layers: [
                    'Салат крупной нарезки — 50 гр.',
                    'Помидоры Черри — 2 шт.',
                    'Черные маслины — 4 шт.'
                ]
            },
            {
                id: 'salad-caesar',
                level: 1,
                name: 'Салат Цезарь',
                hint: 'База 50 г + Черри + сыр + стрипсы',
                layers: [
                    'Салат крупной нарезки — 50 гр.',
                    'Помидоры Черри — 2 шт.',
                    'Тертый сыр — 10 гр.',
                    'Стрипсы — 2 шт. (порезаны на 6 кусочков)'
                ]
            },
            {
                id: 'salad-shrimp',
                level: 1,
                name: 'Салат Цезарь с креветками',
                hint: 'База 50 г + Черри + сыр + креветки',
                layers: [
                    'Салат крупной нарезки — 50 гр.',
                    'Помидоры Черри — 2 шт.',
                    'Тертый сыр — 10 гр.',
                    'Креветки — 3 шт.'
                ]
            },

            // УРОВЕНЬ 2: Базовые бургеры (5-7 слоёв)
            {
                id: 'chickenburger',
                level: 2,
                name: 'Чикенбургер',
                hint: 'Стандартная булочка, 14 г салата, 1 нажатие соуса',
                layers: [
                    'Пенек стандартной булочки',
                    'Котлета Чикенбургер',
                    'Салат мелкой нарезки — 14 гр.',
                    'Соус Традиционный — одно нажатие 15 мл',
                    'Верхушка стандартной булочки'
                ]
            },
            {
                id: 'chicken-hit',
                level: 2,
                name: 'Чикен Хит',
                hint: 'Булочка Квотер, пикантная котлета, 20 г салата, 2 нажатия соуса',
                layers: [
                    'Булочка Квотер — пенек',
                    'Котлета Куриная Пикантная',
                    'Салат мелкой нарезки — 20 гр.',
                    'Соус Традиционный — 2 нажатия по 15 мл',
                    'Булочка Квотер — верхушка'
                ]
            },
            {
                id: 'fish-burger',
                level: 2,
                name: 'Фиш Бургер',
                hint: '1/2 сыра Чеддер кладется ПОД рыбное филе',
                layers: [
                    'Пенек стандартной булочки',
                    'Сыр Чеддер — 1/2',
                    'Рыбное филе — 1 шт.',
                    'Соус Тар-Тар — одно нажатие 20 мл',
                    'Верхушка стандартной булочки'
                ]
            },
            {
                id: 'double-fish-burger',
                level: 2,
                name: 'Двойной Фиш Бургер',
                hint: '1 целый сыр Чеддер МЕЖДУ двумя рыбными филе',
                layers: [
                    'Пенек стандартной булочки',
                    'Рыбное филе — 1 шт.',
                    'Сыр Чеддер — 1 шт.',
                    'Рыбное филе — 1 шт.',
                    'Соус Тар-Тар — одно нажатие 20 мл',
                    'Верхушка стандартной булочки'
                ]
            },
            {
                id: 'hamburger',
                level: 2,
                name: 'Гамбургер',
                hint: 'Без сыра! Мясо 10:1, 1 огурец, кетчуп 10 мл, горчица',
                layers: [
                    'Пенек стандартной булочки',
                    'Мясо 10:1',
                    'Маринованные огурцы — 1 шт.',
                    'Кетчуп — 10 мл, одно прямое нажатие',
                    'Горчица — 0.6 мл, одно нажатие',
                    'Верхушка стандартной булочки'
                ]
            },
            {
                id: 'cheeseburger',
                level: 2,
                name: 'Чизбургер',
                hint: 'Как Гамбургер + 1 ломтик сыра Чеддер на мясо',
                layers: [
                    'Пенек стандартной булочки',
                    'Мясо 10:1',
                    'Сыр Чеддер',
                    'Маринованные огурцы — 1 шт.',
                    'Кетчуп — 10 мл, одно прямое нажатие',
                    'Горчица — 0.6 мл, одно нажатие',
                    'Верхушка стандартной булочки'
                ]
            },

            // УРОВЕНЬ 3: Роллы (4-8 слоёв) — всегда собираются снизу вверх!
            {
                id: 'shrimp-roll',
                level: 3,
                isRoll: true,
                name: 'Шримп Ролл',
                hint: 'Подогретая тортилья, соевый соус 20 мл, 20 г салата, 4 креветки',
                layers: [
                    'Подогретая Тортилья',
                    'Соевый соус — 20 мл',
                    'Салат мелкой нарезки — 20 гр.',
                    'Креветка — 4 шт.'
                ]
            },
            {
                id: 'caesar-roll',
                level: 3,
                isRoll: true,
                name: 'Цезарь Ролл',
                hint: 'Подогретая тортилья, 2×15 мл Традиционного, 20 г салата, тертый сыр, помидор, 2 стрипса',
                layers: [
                    'Подогретая Тортилья',
                    'Соус Традиционный — 2 нажатия по 15 мл',
                    'Салат мелкой нарезки — 20 гр.',
                    'Сыр тертый — 10 гр.',
                    'Помидор — 1 шт.',
                    'Куриные стрипсы — 2 шт.'
                ]
            },
            {
                id: 'big-special-roll',
                level: 3,
                isRoll: true,
                name: 'Биг Спешиал Ролл',
                hint: 'Тортилья, соус 2×10 мл, лук 7 г, салат 20 г, 2 помидора, 2 Эмменталя, 2 мяса 10:1',
                layers: [
                    'Тортилья',
                    'Соус Биг Спешиал — 2 нажатия по 10 мл',
                    'Свежий лук — 7 гр.',
                    'Салат мелкой нарезки — 20 гр.',
                    'Помидор — 2 шт.',
                    'Сыр Эмменталь — 2 шт.',
                    'Мясо 10:1',
                    'Мясо 10:1'
                ]
            },

            // УРОВЕНЬ 4: Многослойные бургеры (8-10 слоёв)
            {
                id: 'big-chicken',
                level: 4,
                name: 'Биг Чикен Бургер',
                hint: 'Булка Биг Спешиал, 2 Эмменталя снизу + 1 сверху грудки, 28 г крупного салата',
                layers: [
                    'Булочка Биг Спешиал — пенек',
                    'Сыр Эмменталь — 2 кусочка',
                    'Куриная грудка',
                    'Сыр Эмменталь — 1 кусочек',
                    'Помидор — 2 кусочка',
                    'Салат крупной нарезки — 28 гр.',
                    'Соус Традиционный — 2 нажатия по 15 мл',
                    'Булочка Биг Спешиал — верхушка'
                ]
            },
            {
                id: 'double-cheeseburger',
                level: 4,
                name: 'Двойной Чизбургер',
                hint: 'Стандартная булка, чередование 2×(Мясо 10:1 + Чеддер), 2 огурца, прямой кетчуп 10 мл',
                layers: [
                    'Пенек стандартной булочки',
                    'Мясо 10:1',
                    'Сыр Чеддер',
                    'Мясо 10:1',
                    'Сыр Чеддер',
                    'Маринованные огурцы — 2 шт.',
                    'Кетчуп — 10 мл, одно прямое нажатие',
                    'Горчица — 0.6 мл, одно нажатие',
                    'Верхушка стандартной булочки'
                ]
            },
            {
                id: 'grand',
                level: 4,
                name: 'Гранд',
                hint: 'Булка Квотер, Чеддер — Мясо 4:1 — Чеддер, 2 огурца, лук 7 г, косой кетчуп 15 мл',
                layers: [
                    'Булочка Квотер — пенек',
                    'Сыр Чеддер',
                    'Мясо 4:1',
                    'Сыр Чеддер',
                    'Маринованные огурцы — 2 шт.',
                    'Свежий лук — 7 гр.',
                    'Кетчуп — 15 мл, косое нажатие',
                    'Горчица — 0.6 мл, одно нажатие',
                    'Булочка Квотер — верхушка'
                ]
            },
            {
                id: 'big-special-junior',
                level: 4,
                name: 'Биг Спешиал Джуниор',
                hint: 'Булка Квотер, Эмменталь — Мясо 4:1 — Эмменталь, 1 помидор, 14 г салата, лук 7 г, соус 2×10 мл',
                layers: [
                    'Булочка Квотер — пенек',
                    'Сыр Эмменталь',
                    'Мясо 4:1',
                    'Сыр Эмменталь',
                    'Помидор — 1 шт.',
                    'Салат мелкой нарезки — 14 гр.',
                    'Свежий лук — 7 гр.',
                    'Соус Биг Спешиал — 2 нажатия по 10 мл',
                    'Булочка Квотер — верхушка'
                ]
            },
            {
                id: 'chicken-premier',
                level: 4,
                name: 'Чикен Премьер',
                hint: 'Булка Квотер, Чеддер, пикантная котлета, 2 бекона параллельно, 1 помидор, 20 г салата, 2 соуса',
                layers: [
                    'Булочка Квотер — пенек',
                    'Сыр Чеддер',
                    'Котлета Куриная Пикантная',
                    'Бекон — 2 кусочка параллельно друг другу',
                    'Помидор — 1 шт.',
                    'Салат мелкой нарезки — 20 гр.',
                    'Кетчуп — одно прямое нажатие 10 мл',
                    'Соус Традиционный — одно нажатие 15 мл',
                    'Булочка Квотер — верхушка'
                ]
            },
            {
                id: 'big-special',
                level: 4,
                name: 'Биг Спешиал',
                hint: 'Булка Биг Спешиал, 2 Эмменталя — Мясо 3:1 — 1 Эмменталь, 2 помидора, 28 г салата, лук 10 г, соус 3×10 мл',
                layers: [
                    'Булочка Биг Спешиал — пенек',
                    'Сыр Эмменталь — 2 шт.',
                    'Мясо 3:1',
                    'Сыр Эмменталь — 1 шт.',
                    'Помидор — 2 шт.',
                    'Салат крупной нарезки — 28 гр.',
                    'Свежий лук — 10 гр.',
                    'Соус Биг Спешиал — 3 нажатия по 10 мл',
                    'Булочка Биг Спешиал — верхушка'
                ]
            },
            {
                id: 'double-grand',
                level: 4,
                name: 'Двойной Гранд',
                hint: 'Булка Квотер, на пенек сразу Мясо 4:1 -> Чеддер -> Мясо 4:1 -> Чеддер, косой кетчуп 15 мл',
                layers: [
                    'Булочка Квотер — пенек',
                    'Мясо 4:1',
                    'Сыр Чеддер',
                    'Мясо 4:1',
                    'Сыр Чеддер',
                    'Маринованные огурцы — 2 шт.',
                    'Свежий лук — 7 гр.',
                    'Кетчуп — 15 мл, косое нажатие',
                    'Горчица — 0.6 мл, одно нажатие',
                    'Булочка Квотер — верхушка'
                ]
            },
            {
                id: 'double-big-special',
                level: 4,
                name: 'Двойной Биг Спешиал',
                hint: 'Булка Биг Спешиал, Мясо 3:1 -> 2 Эмменталя -> Мясо 3:1 -> 1 Эмменталь, 2 помидора, 28 г салата, лук 10 г',
                layers: [
                    'Булочка Биг Спешиал — пенек',
                    'Мясо 3:1',
                    'Сыр Эмменталь — 2 шт.',
                    'Мясо 3:1',
                    'Сыр Эмменталь — 1 шт.',
                    'Помидор — 2 шт.',
                    'Салат крупной нарезки — 28 гр.',
                    'Свежий лук — 10 гр.',
                    'Соус Биг Спешиал — 3 нажатия по 10 мл',
                    'Булочка Биг Спешиал — верхушка'
                ]
            },

            // УРОВЕНЬ 5: Экспертный уровень (11-13 слоёв)
            {
                id: 'grand-de-luxe',
                level: 5,
                name: 'Гранд де Люкс',
                hint: 'Единственный с 3 соусами (Традиционный + Кетчуп косой + Горчица), помидор + 2 огурца',
                layers: [
                    'Булочка Квотер — пенек',
                    'Сыр Чеддер',
                    'Мясо 4:1',
                    'Сыр Чеддер',
                    'Помидор — 1 шт.',
                    'Салат мелкой нарезки — 14 гр.',
                    'Маринованные огурцы — 2 шт.',
                    'Свежий лук — 7 гр.',
                    'Соус Традиционный — 15 мл',
                    'Кетчуп — 15 мл, косое нажатие',
                    'Горчица — 0.6 мл, одно нажатие',
                    'Булочка Квотер — верхушка'
                ]
            },
            {
                id: 'big-hit',
                level: 5,
                name: 'Биг Хит',
                hint: '3 части булки! Внизу огурцы (2 шт.), наверху сыр Чеддер (1 шт.)',
                layers: [
                    'Пенек булочки Биг Хит',
                    'Соус Биг Хит — 15 мл',
                    'Салат мелкой нарезки — 14 гр.',
                    'Маринованные огурцы — 2 шт.',
                    'Мясо 10:1',
                    'Серединка булочки Биг Хит',
                    'Соус Биг Хит — 15 мл',
                    'Салат мелкой нарезки — 14 гр.',
                    'Сыр Чеддер',
                    'Мясо 10:1',
                    'Верхушка булочки Биг Хит'
                ]
            },
            {
                id: 'double-big-hit',
                level: 5,
                name: 'Двойной Биг Хит',
                hint: 'Как Биг Хит, но по 2 котлеты 10:1 на каждый ярус (всего 4 котлеты)',
                layers: [
                    'Пенек булочки Биг Хит',
                    'Соус Биг Хит — 15 мл',
                    'Салат мелкой нарезки — 14 гр.',
                    'Маринованные огурцы — 2 шт.',
                    'Мясо 10:1',
                    'Мясо 10:1',
                    'Серединка булочки Биг Хит',
                    'Соус Биг Хит — 15 мл',
                    'Салат мелкой нарезки — 14 гр.',
                    'Сыр Чеддер',
                    'Мясо 10:1',
                    'Мясо 10:1',
                    'Верхушка булочки Биг Хит'
                ]
            }
        ];

        const LEVELS_INFO = [
            { level: 1, title: 'Уровень 1: Боксы и салаты', desc: '7 позиций • 3-4 компонента' },
            { level: 2, title: 'Уровень 2: Базовые бургеры', desc: '6 позиций • 5-7 слоёв' },
            { level: 3, title: 'Уровень 3: Роллы', desc: '3 позиции • Снизу вверх' },
            { level: 4, title: 'Уровень 4: Многослойные бургеры', desc: '8 позиций • 8-10 слоёв' },
            { level: 5, title: 'Уровень 5: Экспертный уровень', desc: '3 позиции • 11-13 слоёв' }
        ];

        // Состояние приложения
        let activeMode = 'assembly'; // 'assembly' | 'uhc' | 'timers'
        let selectedLevels = new Set([1, 2, 3, 4, 5]);
        let buildDirection = 'top'; // 'top' = с верхушки (сверху вниз), 'bottom' = с пенька (снизу вверх)
        let effectiveDirection = 'top'; // Фактическое направление для текущей позиции (для роллов всегда 'bottom')
        let currentItem = null;
        let targetLayers = []; // слои текущей позиции в нужном порядке сборки
        let currentStepIndex = 0;
        let currentOptions = []; // массив объектов { uid, text, used }
        let scoreCorrect = 0;
        let scoreWrong = 0;
        let isLocked = false;
        let nextRoundTimeout = null;
        let timerInterval = null;

        // Очереди вопросов без повторений и список ошибок за текущую игру
        let assemblyQueue = [];
        let assemblyTotalCount = 0;
        let uhcQueue = [];
        let uhcTotalCount = 0;
        let timersQueue = [];
        let timersTotalCount = 0;
        let sessionMistakes = []; // { mode, item, qType?, title, subtitle, wrongDetail, correctDetail, layers? }

        // =========================================================
        // БАЗА ДАННЫХ: ЛОТКИ UHC И ФРИТЮР (из ваших скриншотов)
        // =========================================================
        const UHC_ITEMS = [
            {
                id: 'uhc-10-1',
                emoji: '🥩',
                name: 'Котлета 10:1',
                tray: 'Янтарный глубокий',
                trayColorEmoji: '🟧',
                time: '10 минут',
                maxTotal: '12 шт. (в стопке по 4 шт.)',
                temp: '75 °C'
            },
            {
                id: 'uhc-4-1',
                emoji: '🥩',
                name: 'Котлета 4:1',
                tray: 'Белый глубокий',
                trayColorEmoji: '⬜',
                time: '10 минут',
                maxTotal: '4 шт. (в стопке по 1 шт.)',
                temp: '75 °C'
            },
            {
                id: 'uhc-3-1',
                emoji: '🥩',
                name: 'Котлета 3:1',
                tray: 'Серый глубокий',
                trayColorEmoji: '🩶',
                time: '15 минут',
                maxTotal: '4 шт. (в стопке по 2 шт.)',
                temp: '75 °C'
            },
            {
                id: 'uhc-spicy',
                emoji: '🍗',
                name: 'Котлета Пикантная',
                tray: 'Черный мелкий с метал. вставкой',
                trayColorEmoji: '⬛',
                time: '20 минут',
                maxTotal: '6 шт. (в стопке по 1 шт.)',
                temp: '93 °C'
            },
            {
                id: 'uhc-nuggets',
                emoji: '🍗',
                name: 'Наггетсы',
                tray: 'Янтарный широкий с метал. вставкой',
                trayColorEmoji: '🟧',
                time: '20 минут',
                maxTotal: '50 шт. (1 пакет)',
                temp: '93 °C'
            },
            {
                id: 'uhc-wings',
                emoji: '🍖',
                name: 'Куриные Крылья',
                tray: 'Желтый с метал. вставкой',
                trayColorEmoji: '🟨',
                time: '20 минут',
                maxTotal: '16–17 шт.',
                temp: '93 °C'
            },
            {
                id: 'uhc-strips',
                emoji: '🍗',
                name: 'Куриные Стрипсы',
                tray: 'Янтарный мелкий с метал. вставкой и желтой клипсой',
                trayColorEmoji: '🟧',
                time: '20 минут',
                maxTotal: '16–17 шт.',
                temp: '93 °C'
            },
            {
                id: 'uhc-breast',
                emoji: '🍗',
                name: 'Куриная грудка',
                tray: 'Янтарный мелкий с метал. вставкой',
                trayColorEmoji: '🟧',
                time: '20 минут',
                maxTotal: '5 шт. (в стопке по 1 шт.)',
                temp: '93 °C'
            },
            {
                id: 'uhc-cheese-snack',
                emoji: '🧀',
                name: 'Сырный продукт',
                tray: 'Зеленый мелкий с метал. вставкой',
                trayColorEmoji: '🟩',
                time: '20 минут',
                maxTotal: '1 сливс',
                temp: '93 °C'
            },
            {
                id: 'uhc-fish',
                emoji: '🐟',
                name: 'Рыбное Филе',
                tray: 'Синий мелкий с метал. вставкой',
                trayColorEmoji: '🟦',
                time: '20 минут',
                maxTotal: '8 шт. (в один ряд, по 1 в стопке)',
                temp: '93 °C'
            },
            {
                id: 'uhc-chickenburger',
                emoji: '🍔',
                name: 'Котлета Чикенбургер',
                tray: 'Белый мелкий с метал. вставкой',
                trayColorEmoji: '⬜',
                time: '20 минут',
                maxTotal: '7 шт. (в стопке по 1 шт.)',
                temp: '93 °C'
            },
            {
                id: 'uhc-shrimp',
                emoji: '🦐',
                name: 'Креветки',
                tray: 'Янтарный мелкий с метал. вставкой и синей клипсой',
                trayColorEmoji: '🟧',
                time: '20 минут',
                maxTotal: '35 шт.',
                temp: '93 °C'
            },
            {
                id: 'uhc-pies',
                emoji: '🥧',
                name: 'Пирожки (в шкафу на прилавке)',
                tray: 'Поднос с тостерной бумагой / шкаф для пирогов',
                trayColorEmoji: '🟫',
                time: '90 минут (остывание 20 мин)',
                maxTotal: 'По принципу FIFO',
                temp: 'Шкаф для пирогов'
            }
        ];

        // =========================================================
        // БАЗА ДАННЫХ: ТАЙМЕРЫ И СРОКИ ХРАНЕНИЯ (из вашего списка)
        // =========================================================
        const TIMER_ITEMS = [
            { id: 't-1', emoji: '🥬', name: 'Салат крупный', location: 'На столе', answer: '1 час' },
            { id: 't-2', emoji: '🥬', name: 'Салат мелкий', location: 'На столе', answer: '1 час' },
            { id: 't-3', emoji: '🧅', name: 'Лук свежий', location: 'На столе', answer: '1 час' },
            { id: 't-4', emoji: '🍅', name: 'Помидоры нарезанные', location: 'На столе', answer: '1 час' },
            { id: 't-5', emoji: '🥬', name: 'Салат крупный', location: 'Под столом в холодильнике', answer: '6 часов' },
            { id: 't-6', emoji: '🥬', name: 'Салат мелкий', location: 'Под столом в холодильнике', answer: '6 часов' },
            { id: 't-7', emoji: '🧅', name: 'Лук свежий', location: 'Под столом в холодильнике', answer: '6 часов' },
            { id: 't-8', emoji: '🥓', name: 'Бекон', location: 'На линии / хранение', answer: '4 часа' },
            { id: 't-9', emoji: '🧅', name: 'Лук сухой (восстановленный)', location: 'На столе / хранение', answer: '4 часа' },
            { id: 't-10', emoji: '🧀', name: 'Сыр тертый', location: 'На столе', answer: '3 часа' },
            { id: 't-11', emoji: '🧀', name: 'Сыр тертый', location: 'В холодильнике в бадейке', answer: '24 часа' },
            { id: 't-12', emoji: '🧀', name: 'Сыр Чеддер', location: 'На столе', answer: '2 часа' },
            { id: 't-13', emoji: '🧀', name: 'Сыр Эмменталь', location: 'На столе', answer: '2 часа' },
            { id: 't-14', emoji: '🧀', name: 'Сыр Чеддер', location: 'Под столом в холодильнике', answer: '7 часов' },
            { id: 't-15', emoji: '🧀', name: 'Сыр Эмменталь', location: 'Под столом в холодильнике', answer: '3 часа' },
            { id: 't-16', emoji: '🥩', name: 'Ростбиф', location: 'На столе / хранение', answer: '2 часа' },
            { id: 't-17', emoji: '🥒', name: 'Маринованные огурцы', location: 'В лотке / хранение', answer: '24 часа' },
            { id: 't-18', emoji: '🍅', name: 'Кетчуп', location: 'На дозаторе', answer: '24 часа' },
            { id: 't-19', emoji: '🍅', name: 'Кетчуп', location: 'В пакете', answer: '2 суток' },
            { id: 't-20', emoji: '🟡', name: 'Горчица', location: 'В дозаторе', answer: '24 часа' },
            { id: 't-21', emoji: '🟡', name: 'Горчица', location: 'В пакете', answer: '5 суток' },
            { id: 't-22', emoji: '🫒', name: 'Маслины', location: 'Хранение после вскрытия', answer: '3 суток' },
            { id: 't-23', emoji: '🍅', name: 'Помидоры Черри', location: 'Хранение', answer: '24 часа' },
            { id: 't-24', emoji: '🥣', name: 'Соусы (другие)', location: 'В пакетах', answer: '2 суток' },
            { id: 't-25', emoji: '🧴', name: 'Соусы (залитые)', location: 'В бутылках', answer: '24 часа' }
        ];

        const ALL_TIMER_OPTIONS = ['1 час', '2 часа', '3 часа', '4 часа', '6 часов', '7 часов', '24 часа', '2 суток', '3 суток', '5 суток'];

        // Переключение вкладок между тренажерами
        function switchMode(mode) {
            clearTimers();
            activeMode = mode;

            const tabs = {
                assembly: document.getElementById('tab-assembly'),
                uhc: document.getElementById('tab-uhc'),
                timers: document.getElementById('tab-timers')
            };

            Object.keys(tabs).forEach(key => {
                if (key === mode) {
                    tabs[key].className = 'py-1.5 px-2 rounded-xl text-xs font-extrabold transition flex items-center justify-center gap-1 bg-[#E84E0F] text-white shadow-sm';
                } else {
                    tabs[key].className = 'py-1.5 px-2 rounded-xl text-xs font-extrabold transition flex items-center justify-center gap-1 text-emerald-100 hover:bg-white/10';
                }
            });

            document.getElementById('mode-assembly-wrapper').classList.toggle('hidden', mode !== 'assembly');
            document.getElementById('mode-uhc-wrapper').classList.toggle('hidden', mode !== 'uhc');
            document.getElementById('mode-timers-wrapper').classList.toggle('hidden', mode !== 'timers');

            showMenu();
        }

        // Переключение направления сборки
        function setBuildDirection(dir) {
            buildDirection = dir;
            const topBtn = document.getElementById('dir-top-btn');
            const bottomBtn = document.getElementById('dir-bottom-btn');

            if (dir === 'top') {
                topBtn.className = 'p-2.5 rounded-xl border-2 text-left transition flex items-center justify-between bg-[#1C4D2B] border-[#1C4D2B] text-white shadow-sm';
                bottomBtn.className = 'p-2.5 rounded-xl border-2 text-left transition flex items-center justify-between bg-white border-stone-200 text-stone-700 hover:bg-stone-50';
            } else {
                bottomBtn.className = 'p-2.5 rounded-xl border-2 text-left transition flex items-center justify-between bg-[#1C4D2B] border-[#1C4D2B] text-white shadow-sm';
                topBtn.className = 'p-2.5 rounded-xl border-2 text-left transition flex items-center justify-between bg-white border-stone-200 text-stone-700 hover:bg-stone-50';
            }
        }

        // Инициализация стартового экрана
        function initStartScreen() {
            const container = document.getElementById('levels-container');
            container.innerHTML = '';

            LEVELS_INFO.forEach(lvl => {
                const isChecked = selectedLevels.has(lvl.level);
                const card = document.createElement('div');
                card.className = `p-2.5 rounded-xl border-2 cursor-pointer transition flex items-center gap-2.5 ${
                    isChecked ? 'bg-[#1C4D2B]/5 border-[#1C4D2B] shadow-2xs' : 'bg-white border-stone-200 hover:bg-stone-50'
                }`;
                card.onclick = () => toggleLevel(lvl.level);

                card.innerHTML = `
                    <div class="w-4 h-4 rounded flex items-center justify-center border-2 shrink-0 ${
                        isChecked ? 'bg-[#1C4D2B] border-[#1C4D2B] text-white' : 'border-stone-300 bg-white'
                    }">
                        ${isChecked ? '<svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7"></path></svg>' : ''}
                    </div>
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-extrabold text-stone-800 leading-tight truncate">${lvl.title}</div>
                        <div class="text-[11px] text-stone-500 font-medium truncate">${lvl.desc}</div>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        function toggleLevel(level) {
            if (selectedLevels.has(level)) {
                if (selectedLevels.size > 1) {
                    selectedLevels.delete(level);
                }
            } else {
                selectedLevels.add(level);
            }
            initStartScreen();
        }

        function toggleAllLevels() {
            if (selectedLevels.size === 5) {
                selectedLevels = new Set([2]); // оставляем базовые бургеры по умолчанию при сбросе
            } else {
                selectedLevels = new Set([1, 2, 3, 4, 5]);
            }
            initStartScreen();
        }

        function showMenu() {
            clearTimers();
            document.getElementById('stats-bar').classList.add('hidden');
            document.getElementById('summary-screen').classList.add('hidden');

            // Скрываем игровые экраны всех режимов и показываем стартовые
            document.getElementById('game-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.remove('flex');
            document.getElementById('start-screen').classList.remove('hidden');

            document.getElementById('uhc-game-screen').classList.add('hidden');
            document.getElementById('uhc-game-screen').classList.remove('flex');
            document.getElementById('uhc-start-screen').classList.remove('hidden');

            document.getElementById('timers-game-screen').classList.add('hidden');
            document.getElementById('timers-game-screen').classList.remove('flex');
            document.getElementById('timers-start-screen').classList.remove('hidden');
        }

        function startGame(customItems = null) {
            scoreCorrect = 0;
            scoreWrong = 0;
            sessionMistakes = [];
            updateScoreUI();

            const pool = customItems || MENU_ITEMS.filter(item => selectedLevels.has(item.level));
            assemblyQueue = shuffleArray(pool);
            assemblyTotalCount = assemblyQueue.length;

            document.getElementById('summary-screen').classList.add('hidden');
            document.getElementById('start-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.remove('hidden');
            document.getElementById('game-screen').classList.add('flex');
            document.getElementById('stats-bar').classList.remove('hidden');

            loadNextItem();
        }

        function clearTimers() {
            if (nextRoundTimeout) clearTimeout(nextRoundTimeout);
            if (timerInterval) clearInterval(timerInterval);
        }

        // Перемешивание массива (Фишер-Йетс)
        function shuffleArray(array) {
            const arr = [...array];
            for (let i = arr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [arr[i], arr[j]] = [arr[j], arr[i]];
            }
            return arr;
        }

        // Загрузка следующей позиции из очереди без повторений
        function loadNextItem() {
            clearTimers();
            isLocked = false;
            currentStepIndex = 0;

            if (assemblyQueue.length === 0) {
                showSessionSummary();
                return;
            }

            currentItem = assemblyQueue.shift();
            const currentNumber = assemblyTotalCount - assemblyQueue.length;

            // Для роллов ВСЕГДА сборка снизу вверх (от тортильи к начинке)
            effectiveDirection = currentItem.isRoll ? 'bottom' : buildDirection;

            // Формируем целевой массив слоев в нужном направлении
            targetLayers = effectiveDirection === 'top' 
                ? [...currentItem.layers].reverse() 
                : [...currentItem.layers];

            // Создаем список кнопок из всех слоев текущего бургера/позиции в случайном порядке
            const rawOptions = targetLayers.map((layerText, index) => ({
                uid: `opt-${index}-${Math.random().toString(36).substr(2, 5)}`,
                text: layerText,
                used: false
            }));

            currentOptions = shuffleArray(rawOptions);

            // Сброс UI
            document.getElementById('feedback-banner').classList.add('hidden');
            document.getElementById('correct-recipe-box').classList.add('hidden');
            document.getElementById('options-container').classList.remove('hidden');

            document.getElementById('item-level-badge').textContent = `Уровень ${currentItem.level} • Позиция ${currentNumber} из ${assemblyTotalCount}`;
            document.getElementById('item-title').textContent = currentItem.name;
            document.getElementById('item-hint').textContent = currentItem.hint;

            // Показываем бейдж принудительной сборки снизу вверх для роллов
            const rollBadge = document.getElementById('roll-force-badge');
            if (currentItem.isRoll) {
                rollBadge.classList.remove('hidden');
            } else {
                rollBadge.classList.add('hidden');
            }

            // Обновляем подпись и визуальное направление стека
            const stackContainer = document.getElementById('assembled-stack');
            const stackLabel = document.getElementById('stack-direction-label');
            if (effectiveDirection === 'top') {
                stackLabel.textContent = 'Собранные слои (с верхушки к пеньку):';
                stackContainer.classList.remove('flex-col-reverse');
                stackContainer.classList.add('flex-col');
            } else {
                stackLabel.textContent = currentItem.isRoll 
                    ? 'Собранные слои ролла (снизу вверх):' 
                    : 'Собранные слои (от пенька к верхушке):';
                stackContainer.classList.remove('flex-col');
                stackContainer.classList.add('flex-col-reverse');
            }

            updateProgressUI();
            renderAssembledStack();
            renderOptionsGrid();
        }

        function updateScoreUI() {
            document.getElementById('score-correct').textContent = scoreCorrect;
            document.getElementById('score-wrong').textContent = scoreWrong;
        }

        function updateProgressUI() {
            const total = targetLayers.length;
            const pct = Math.round((currentStepIndex / total) * 100);
            document.getElementById('progress-bar').style.width = `${pct}%`;
            document.getElementById('item-progress-text').textContent = `Слой ${currentStepIndex} из ${total}`;
            
            if (currentStepIndex < total) {
                document.getElementById('step-indicator').textContent = `Выберите ${currentStepIndex + 1}-й слой`;
            } else {
                document.getElementById('step-indicator').textContent = `Готово!`;
            }
        }

        // Отрисовка уже собранных слоев
        function renderAssembledStack() {
            const stackContainer = document.getElementById('assembled-stack');
            stackContainer.innerHTML = '';

            if (currentStepIndex === 0) {
                stackContainer.innerHTML = `
                    <div class="text-center text-sm text-stone-400 py-2 font-medium">
                        Нажимайте на ингредиенты снизу в правильном порядке
                    </div>
                `;
                return;
            }

            for (let i = 0; i < currentStepIndex; i++) {
                const layerText = targetLayers[i];
                const emoji = getIngredientEmoji(layerText);
                const badge = document.createElement('div');
                badge.className = 'bg-white border-2 border-[#1C4D2B]/30 text-stone-900 px-3.5 py-2.5 rounded-xl text-sm font-bold flex items-center justify-between shadow-2xs animate-pop';
                badge.innerHTML = `
                    <div class="flex items-center gap-2.5">
                        <span class="w-5 h-5 rounded-full bg-[#1C4D2B] text-white text-xs flex items-center justify-center font-extrabold shrink-0">${i + 1}</span>
                        <span class="text-lg leading-none">${emoji}</span>
                        <span>${layerText}</span>
                    </div>
                    <span class="text-[#1C4D2B] text-sm font-extrabold">✓</span>
                `;
                stackContainer.appendChild(badge);
            }
        }

        // Отрисовка кнопок выбора в рандомном порядке (компактный вид для 9:16)
        function renderOptionsGrid() {
            const grid = document.getElementById('ingredients-grid');
            grid.innerHTML = '';

            currentOptions.forEach(opt => {
                const btn = document.createElement('button');
                btn.disabled = opt.used || isLocked;
                const emoji = getIngredientEmoji(opt.text);
                
                if (opt.used) {
                    btn.className = 'py-2.5 px-3 rounded-xl border border-stone-200 bg-stone-100 text-stone-400 text-left text-xs sm:text-sm font-semibold line-through opacity-45 cursor-not-allowed transition flex items-center gap-2';
                } else {
                    btn.className = 'py-2.5 px-3 rounded-xl border-2 border-stone-200 bg-white hover:border-[#E84E0F] hover:bg-[#E84E0F]/5 active:scale-[0.98] text-stone-800 text-left text-xs sm:text-sm font-bold shadow-2xs transition cursor-pointer flex items-center justify-between gap-2';
                }

                btn.innerHTML = `
                    <div class="flex items-center gap-2 min-w-0">
                        <span class="text-lg leading-none shrink-0">${emoji}</span>
                        <span class="leading-snug">${opt.text}</span>
                    </div>
                    ${!opt.used ? '<span class="text-stone-300 text-base font-bold leading-none shrink-0">+</span>' : ''}
                `;

                btn.onclick = () => handleOptionClick(opt);
                grid.appendChild(btn);
            });
        }

        // Обработка нажатия на ингредиент
        function handleOptionClick(selectedOption) {
            if (isLocked || selectedOption.used) return;

            const expectedLayerText = targetLayers[currentStepIndex];

            // Сравниваем текст выбранного слоя с ожидаемым слоем по порядку
            if (selectedOption.text === expectedLayerText) {
                // ВЕРНЫЙ СЛОЙ
                selectedOption.used = true;
                currentStepIndex++;
                updateProgressUI();
                renderAssembledStack();
                renderOptionsGrid();

                // Проверяем, собран ли весь бургер/позиция
                if (currentStepIndex === targetLayers.length) {
                    handleRoundComplete(true);
                }
            } else {
                // НЕВЕРНЫЙ СЛОЙ -> Сразу завершаем раунд как ошибочный и даем другой бургер
                handleRoundComplete(false, selectedOption.text, expectedLayerText);
            }
        }

        // Завершение раунда (Верно или Не верно)
        function handleRoundComplete(isSuccess, wrongChoice = '', expectedChoice = '') {
            isLocked = true;
            renderOptionsGrid();

            const banner = document.getElementById('feedback-banner');
            const icon = document.getElementById('feedback-icon');
            const title = document.getElementById('feedback-title');
            const desc = document.getElementById('feedback-desc');
            const recipeBox = document.getElementById('correct-recipe-box');
            const recipeHeader = document.getElementById('correct-recipe-header');
            const recipeList = document.getElementById('correct-recipe-list');
            const optionsContainer = document.getElementById('options-container');

            optionsContainer.classList.add('hidden');
            banner.classList.remove('hidden', 'bg-emerald-50', 'border-[#1C4D2B]', 'text-emerald-950', 'bg-rose-50', 'border-rose-400', 'text-rose-950', 'animate-shake');

            let delaySeconds = 2;

            if (isSuccess) {
                scoreCorrect++;
                updateScoreUI();

                banner.classList.add('bg-emerald-50', 'border-[#1C4D2B]', 'text-emerald-950');
                icon.textContent = '🎉';
                title.textContent = 'ВЕРНО!';
                desc.textContent = `Позиция «${currentItem.name}» собрана идеально по стандарту!`;
                recipeBox.classList.add('hidden');
                delaySeconds = 2;
            } else {
                scoreWrong++;
                updateScoreUI();

                // Сохраняем ошибку в итоговый отчет (позиция не возвращается в очередь и не повторяется)
                sessionMistakes.push({
                    mode: 'assembly',
                    item: currentItem,
                    title: `🍔 ${currentItem.name}`,
                    subtitle: `Уровень ${currentItem.level}`,
                    wrongDetail: `Ошибка на ${currentStepIndex + 1}-м слое: выбрано «${wrongChoice}» вместо «${expectedChoice}»`,
                    layers: [...targetLayers]
                });

                banner.classList.add('bg-rose-50', 'border-rose-400', 'text-rose-950', 'animate-shake');
                icon.textContent = '❌';
                title.textContent = 'НЕ ВЕРНО!';
                desc.innerHTML = `Вы нажали: <span class="underline font-extrabold">${wrongChoice}</span>.<br>Нужно было: <span class="font-extrabold">${expectedChoice}</span>.`;

                // Показываем полный правильный состав в выбранном направлении
                recipeHeader.textContent = effectiveDirection === 'top' 
                    ? 'Правильный порядок сборки (с верхушки к пеньку):' 
                    : (currentItem.isRoll ? 'Правильный порядок сборки ролла (снизу вверх):' : 'Правильный порядок сборки (от пенька к верхушке):');

                recipeList.innerHTML = '';
                targetLayers.forEach(layer => {
                    const li = document.createElement('li');
                    li.textContent = `${getIngredientEmoji(layer)} ${layer}`;
                    recipeList.appendChild(li);
                });
                recipeBox.classList.remove('hidden');
                delaySeconds = 3;
            }

            // Обратный отсчет до следующей позиции или завершения
            let remaining = delaySeconds;
            const isLast = assemblyQueue.length === 0;
            const timerParent = document.getElementById('next-timer').parentElement;
            timerParent.innerHTML = isLast 
                ? `Итоги игры через <span id="next-timer">${remaining}</span> сек...` 
                : `Следующая позиция через <span id="next-timer">${remaining}</span> сек...`;

            timerInterval = setInterval(() => {
                remaining--;
                if (remaining > 0) {
                    const el = document.getElementById('next-timer');
                    if (el) el.textContent = remaining;
                }
            }, 1000);

            nextRoundTimeout = setTimeout(() => {
                loadNextItem();
            }, delaySeconds * 1000);
        }

        // Запуск инициализации при загрузке
        window.onload = function() {
            initTheme();
            initStartScreen();
            initCheatSheets();
        };

        // Управление светлой и темной темой
        function initTheme() {
            const savedTheme = localStorage.getItem('vit_trainer_theme');
            if (savedTheme === 'dark') {
                document.body.classList.add('dark-theme');
                document.getElementById('theme-toggle-btn').textContent = '☀️';
            }
        }

        function toggleTheme() {
            const isDark = document.body.classList.toggle('dark-theme');
            const btn = document.getElementById('theme-toggle-btn');
            if (isDark) {
                btn.textContent = '☀️';
                localStorage.setItem('vit_trainer_theme', 'dark');
            } else {
                btn.textContent = '🌙';
                localStorage.setItem('vit_trainer_theme', 'light');
            }
        }

        // Заполнение шпаргалок для UHC и Таймеров
        function initCheatSheets() {
            const uhcList = document.getElementById('uhc-cheatsheet-list');
            uhcList.innerHTML = UHC_ITEMS.map(item => `
                <div class="p-3 rounded-xl bg-[#F7F4F0] border border-stone-200 flex items-start gap-2.5">
                    <span class="text-xl shrink-0">${item.emoji}</span>
                    <div class="flex-1">
                        <div class="font-extrabold text-stone-900">${item.name}</div>
                        <div class="text-stone-700">${item.trayColorEmoji} Лоток: <span class="font-bold">${item.tray}</span></div>
                        <div class="text-stone-600 text-xs mt-0.5">⏱️ ${item.time} • 📦 Макс: ${item.maxTotal}</div>
                    </div>
                </div>
            `).join('');

            const timersList = document.getElementById('timers-cheatsheet-list');
            timersList.innerHTML = TIMER_ITEMS.map(item => `
                <div class="p-2.5 rounded-xl bg-[#F7F4F0] border border-stone-200 flex items-center justify-between gap-2">
                    <div class="flex items-center gap-2">
                        <span class="text-lg shrink-0">${item.emoji}</span>
                        <div>
                            <div class="font-extrabold text-stone-900 leading-tight">${item.name}</div>
                            <div class="text-xs text-stone-500">${item.location}</div>
                        </div>
                    </div>
                    <span class="px-2.5 py-1 bg-[#1C4D2B] text-white rounded-lg text-xs font-extrabold shrink-0">${item.answer}</span>
                </div>
            `).join('');
        }

        function toggleUhcCheatSheet() {
            document.getElementById('uhc-cheatsheet').classList.toggle('hidden');
        }

        function toggleTimersCheatSheet() {
            document.getElementById('timers-cheatsheet').classList.toggle('hidden');
        }

        // =========================================================
        // ЛОГИКА ТРЕНАЖЕРА 2: ЛОТКИ UHC И КОЛИЧЕСТВО ШТУК
        // =========================================================
        function buildAllUhcTasks() {
            const tasks = [];
            const questionTypes = ['tray', 'maxTotal', 'time'];
            UHC_ITEMS.forEach(item => {
                questionTypes.forEach(qType => {
                    tasks.push({ item, qType });
                });
            });
            return tasks;
        }

        function startUhcGame(customTasks = null) {
            scoreCorrect = 0;
            scoreWrong = 0;
            sessionMistakes = [];
            updateScoreUI();

            const pool = customTasks || buildAllUhcTasks();
            uhcQueue = shuffleArray(pool);
            uhcTotalCount = uhcQueue.length;

            document.getElementById('summary-screen').classList.add('hidden');
            document.getElementById('uhc-start-screen').classList.add('hidden');
            document.getElementById('uhc-game-screen').classList.remove('hidden');
            document.getElementById('uhc-game-screen').classList.add('flex');
            document.getElementById('stats-bar').classList.remove('hidden');

            loadNextUhcQuestion();
        }

        function loadNextUhcQuestion() {
            clearTimers();
            isLocked = false;

            if (uhcQueue.length === 0) {
                showSessionSummary();
                return;
            }

            const task = uhcQueue.shift();
            const item = task.item;
            const qType = task.qType;
            const currentNum = uhcTotalCount - uhcQueue.length;

            let qBadge = '';
            let qText = '';
            let correctAnswer = '';
            let distractors = [];

            if (qType === 'tray') {
                qBadge = `📥 Выбор лотка • ${currentNum} из ${uhcTotalCount}`;
                qText = 'В какой лоток выкладывается этот продукт?';
                correctAnswer = `${item.trayColorEmoji} ${item.tray}`;
                const allTrays = [...new Set(UHC_ITEMS.map(x => `${x.trayColorEmoji} ${x.tray}`))];
                distractors = shuffleArray(allTrays.filter(t => t !== correctAnswer)).slice(0, 3);
            } else if (qType === 'maxTotal') {
                qBadge = `🔢 Максимум штук • ${currentNum} из ${uhcTotalCount}`;
                qText = 'Сколько максимум штук помещается в лоток?';
                correctAnswer = `📦 ${item.maxTotal}`;
                const allCounts = [...new Set(UHC_ITEMS.map(x => `📦 ${x.maxTotal}`))];
                distractors = shuffleArray(allCounts.filter(c => c !== correctAnswer)).slice(0, 3);
            } else {
                qBadge = `⏱️ Таймер UHC • ${currentNum} из ${uhcTotalCount}`;
                qText = 'Сколько составляет срок хранения готового продукта?';
                correctAnswer = `⏱️ ${item.time}`;
                const allTimes = [...new Set(UHC_ITEMS.map(x => `⏱️ ${x.time}`))];
                distractors = shuffleArray(allTimes.filter(t => t !== correctAnswer)).slice(0, 3);
            }

            const options = shuffleArray([correctAnswer, ...distractors]);

            document.getElementById('uhc-feedback-banner').classList.add('hidden');
            document.getElementById('uhc-options-container').classList.remove('hidden');

            document.getElementById('uhc-q-type').textContent = qBadge;
            document.getElementById('uhc-product-emoji').textContent = item.emoji;
            document.getElementById('uhc-product-name').textContent = item.name;
            document.getElementById('uhc-question-text').textContent = qText;

            const grid = document.getElementById('uhc-options-grid');
            grid.innerHTML = '';

            options.forEach(optText => {
                const btn = document.createElement('button');
                btn.className = 'p-4 rounded-2xl border-2 border-stone-200 bg-white hover:border-[#E84E0F] hover:bg-[#E84E0F]/5 active:scale-[0.98] text-stone-800 text-left text-sm sm:text-base font-bold shadow-2xs transition cursor-pointer flex items-center justify-between gap-2';
                btn.innerHTML = `<span>${optText}</span><span class="text-stone-300 font-bold">➔</span>`;
                btn.onclick = () => handleUhcAnswer(optText === correctAnswer, optText, correctAnswer, task);
                grid.appendChild(btn);
            });
        }

        function handleUhcAnswer(isSuccess, chosen, correct, task) {
            if (isLocked) return;
            isLocked = true;

            const item = task.item;
            const banner = document.getElementById('uhc-feedback-banner');
            const icon = document.getElementById('uhc-feedback-icon');
            const title = document.getElementById('uhc-feedback-title');
            const desc = document.getElementById('uhc-feedback-desc');
            const fullCard = document.getElementById('uhc-full-card');

            document.getElementById('uhc-options-container').classList.add('hidden');
            banner.classList.remove('hidden', 'bg-emerald-50', 'border-[#1C4D2B]', 'text-emerald-950', 'bg-rose-50', 'border-rose-400', 'text-rose-950', 'animate-shake');

            let delay = 2;
            if (isSuccess) {
                scoreCorrect++;
                updateScoreUI();
                banner.classList.add('bg-emerald-50', 'border-[#1C4D2B]', 'text-emerald-950');
                icon.textContent = '🎉';
                title.textContent = 'ВЕРНО!';
                desc.textContent = `Отлично! Правильный ответ: ${correct}`;
            } else {
                scoreWrong++;
                updateScoreUI();

                const qLabel = task.qType === 'tray' ? 'Выбор лотка' : (task.qType === 'maxTotal' ? 'Максимум штук' : 'Время хранения');
                sessionMistakes.push({
                    mode: 'uhc',
                    task: task,
                    title: `${item.emoji} ${item.name}`,
                    subtitle: qLabel,
                    wrongDetail: `Ваш ответ: ${chosen}`,
                    correctDetail: `Правильно: ${correct}`
                });

                banner.classList.add('bg-rose-50', 'border-rose-400', 'text-rose-950', 'animate-shake');
                icon.textContent = '❌';
                title.textContent = 'НЕ ВЕРНО!';
                desc.innerHTML = `Вы выбрали: <span class="underline font-extrabold">${chosen}</span>.<br>Правильно: <span class="font-extrabold">${correct}</span>`;
                delay = 3;
            }

            fullCard.innerHTML = `
                <div>${item.emoji} <b>${item.name}</b></div>
                <div>${item.trayColorEmoji} Лоток: <b>${item.tray}</b></div>
                <div>📦 Макс. кол-во: <b>${item.maxTotal}</b></div>
                <div>⏱️ Время хранения: <b>${item.time}</b> (${item.temp})</div>
            `;

            let rem = delay;
            const isLast = uhcQueue.length === 0;
            const timerParent = document.getElementById('uhc-next-timer').parentElement;
            timerParent.innerHTML = isLast 
                ? `Итоги игры через <span id="uhc-next-timer">${rem}</span> сек...` 
                : `Следующий вопрос через <span id="uhc-next-timer">${rem}</span> сек...`;

            timerInterval = setInterval(() => {
                rem--;
                if (rem > 0) {
                    const el = document.getElementById('uhc-next-timer');
                    if (el) el.textContent = rem;
                }
            }, 1000);

            nextRoundTimeout = setTimeout(loadNextUhcQuestion, delay * 1000);
        }

        // =========================================================
        // ЛОГИКА ТРЕНАЖЕРА 3: ТАЙМЕРЫ ХРАНЕНИЯ
        // =========================================================
        function startTimersGame(customItems = null) {
            scoreCorrect = 0;
            scoreWrong = 0;
            sessionMistakes = [];
            updateScoreUI();

            const pool = customItems || TIMER_ITEMS;
            timersQueue = shuffleArray(pool);
            timersTotalCount = timersQueue.length;

            document.getElementById('summary-screen').classList.add('hidden');
            document.getElementById('timers-start-screen').classList.add('hidden');
            document.getElementById('timers-game-screen').classList.remove('hidden');
            document.getElementById('timers-game-screen').classList.add('flex');
            document.getElementById('stats-bar').classList.remove('hidden');

            loadNextTimerQuestion();
        }

        function loadNextTimerQuestion() {
            clearTimers();
            isLocked = false;

            if (timersQueue.length === 0) {
                showSessionSummary();
                return;
            }

            const item = timersQueue.shift();
            const currentNum = timersTotalCount - timersQueue.length;

            const distractors = shuffleArray(ALL_TIMER_OPTIONS.filter(t => t !== item.answer)).slice(0, 3);
            const options = shuffleArray([item.answer, ...distractors]);

            document.getElementById('timer-feedback-banner').classList.add('hidden');
            document.getElementById('timer-options-container').classList.remove('hidden');

            document.getElementById('timer-location-badge').textContent = `📍 ${item.location} • ${currentNum} из ${timersTotalCount}`;
            document.getElementById('timer-product-emoji').textContent = item.emoji;
            document.getElementById('timer-product-name').textContent = item.name;
            document.getElementById('timer-question-text').textContent = `Условие: ${item.location}. Какой таймер ставим?`;

            const grid = document.getElementById('timer-options-grid');
            grid.innerHTML = '';

            options.forEach(optTime => {
                const btn = document.createElement('button');
                btn.className = 'p-4 rounded-2xl border-2 border-stone-200 bg-white hover:border-[#E84E0F] hover:bg-[#E84E0F]/5 active:scale-[0.98] text-stone-800 text-center text-base sm:text-lg font-extrabold shadow-2xs transition cursor-pointer flex items-center justify-center gap-2';
                btn.innerHTML = `<span>⏱️</span><span>${optTime}</span>`;
                btn.onclick = () => handleTimerAnswer(optTime === item.answer, optTime, item);
                grid.appendChild(btn);
            });
        }

        function handleTimerAnswer(isSuccess, chosen, item) {
            if (isLocked) return;
            isLocked = true;

            const banner = document.getElementById('timer-feedback-banner');
            const icon = document.getElementById('timer-feedback-icon');
            const title = document.getElementById('timer-feedback-title');
            const desc = document.getElementById('timer-feedback-desc');

            document.getElementById('timer-options-container').classList.add('hidden');
            banner.classList.remove('hidden', 'bg-emerald-50', 'border-[#1C4D2B]', 'text-emerald-950', 'bg-rose-50', 'border-rose-400', 'text-rose-950', 'animate-shake');

            let delay = 2;
            if (isSuccess) {
                scoreCorrect++;
                updateScoreUI();
                banner.classList.add('bg-emerald-50', 'border-[#1C4D2B]', 'text-emerald-950');
                icon.textContent = '🎉';
                title.textContent = 'ВЕРНО!';
                desc.innerHTML = `${item.emoji} <b>${item.name}</b> (${item.location}) — <b>${item.answer}</b>.`;
            } else {
                scoreWrong++;
                updateScoreUI();

                sessionMistakes.push({
                    mode: 'timers',
                    item: item,
                    title: `${item.emoji} ${item.name}`,
                    subtitle: item.location,
                    wrongDetail: `Ваш ответ: ${chosen}`,
                    correctDetail: `Правильный таймер: ${item.answer}`
                });

                banner.classList.add('bg-rose-50', 'border-rose-400', 'text-rose-950', 'animate-shake');
                icon.textContent = '❌';
                title.textContent = 'НЕ ВЕРНО!';
                desc.innerHTML = `Вы выбрали: <span class="underline font-extrabold">${chosen}</span>.<br>${item.emoji} <b>${item.name}</b> (${item.location}) хранится: <span class="font-extrabold text-lg">${item.answer}</span>`;
                delay = 3;
            }

            let rem = delay;
            const isLast = timersQueue.length === 0;
            const timerParent = document.getElementById('timer-next-timer').parentElement;
            timerParent.innerHTML = isLast 
                ? `Итоги игры через <span id="timer-next-timer">${rem}</span> сек...` 
                : `Следующий продукт через <span id="timer-next-timer">${rem}</span> сек...`;

            timerInterval = setInterval(() => {
                rem--;
                if (rem > 0) {
                    const el = document.getElementById('timer-next-timer');
                    if (el) el.textContent = rem;
                }
            }, 1000);

            nextRoundTimeout = setTimeout(loadNextTimerQuestion, delay * 1000);
        }

        // =========================================================
        // ИТОГОВЫЙ ЭКРАН ЗАВЕРШЕНИЯ ИГРЫ И РАБОТА НАД ОШИБКАМИ
        // =========================================================
        function showSessionSummary() {
            clearTimers();

            // Скрываем игровые контейнеры всех трех режимов
            document.getElementById('game-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.remove('flex');
            document.getElementById('uhc-game-screen').classList.add('hidden');
            document.getElementById('uhc-game-screen').classList.remove('flex');
            document.getElementById('timers-game-screen').classList.add('hidden');
            document.getElementById('timers-game-screen').classList.remove('flex');

            const summaryScreen = document.getElementById('summary-screen');
            summaryScreen.classList.remove('hidden');

            document.getElementById('summary-correct-count').textContent = scoreCorrect;
            document.getElementById('summary-wrong-count').textContent = scoreWrong;

            const mistakesWrapper = document.getElementById('summary-mistakes-wrapper');
            const mistakesList = document.getElementById('summary-mistakes-list');
            const perfectBox = document.getElementById('summary-perfect-box');
            const retryBtn = document.getElementById('retry-mistakes-btn');
            const summaryIcon = document.getElementById('summary-icon');
            const summaryTitle = document.getElementById('summary-title');
            const summarySubtitle = document.getElementById('summary-subtitle');

            if (sessionMistakes.length === 0) {
                summaryIcon.textContent = '🏆';
                summaryTitle.textContent = 'Идеальный результат!';
                summarySubtitle.textContent = 'Все вопросы пройдены без единой ошибки.';
                mistakesWrapper.classList.add('hidden');
                perfectBox.classList.remove('hidden');
                retryBtn.classList.add('hidden');
            } else {
                summaryIcon.textContent = '📊';
                summaryTitle.textContent = 'Игра окончена';
                summarySubtitle.textContent = `Пройдено вопросов: ${scoreCorrect + scoreWrong}. Разберите допущенные ошибки ниже:`;
                mistakesWrapper.classList.remove('hidden');
                perfectBox.classList.add('hidden');
                retryBtn.classList.remove('hidden');

                mistakesList.innerHTML = sessionMistakes.map((m, idx) => {
                    if (m.mode === 'assembly') {
                        const layersHtml = m.layers.map((l, i) => `<li>${getIngredientEmoji(l)} ${l}</li>`).join('');
                        return `
                            <div class="p-4 rounded-2xl bg-[#F7F4F0] border border-stone-200 text-left">
                                <div class="flex items-center justify-between gap-2 mb-1">
                                    <span class="font-extrabold text-stone-900 text-base">${idx + 1}. ${m.title}</span>
                                    <span class="text-xs font-bold px-2 py-0.5 bg-rose-100 text-rose-800 rounded-md">${m.subtitle}</span>
                                </div>
                                <div class="text-xs font-bold text-rose-700 mb-2">${m.wrongDetail}</div>
                                <div class="bg-white p-3 rounded-xl border border-stone-200 text-xs text-stone-700">
                                    <div class="font-extrabold text-[#1C4D2B] mb-1">Правильный состав:</div>
                                    <ol class="list-decimal list-inside space-y-1 font-semibold">${layersHtml}</ol>
                                </div>
                            </div>
                        `;
                    } else {
                        return `
                            <div class="p-4 rounded-2xl bg-[#F7F4F0] border border-stone-200 text-left">
                                <div class="flex items-center justify-between gap-2 mb-1">
                                    <span class="font-extrabold text-stone-900 text-base">${idx + 1}. ${m.title}</span>
                                    <span class="text-xs font-bold px-2 py-0.5 bg-stone-200 text-stone-700 rounded-md">${m.subtitle}</span>
                                </div>
                                <div class="text-xs font-bold text-rose-700">${m.wrongDetail}</div>
                                <div class="text-xs font-extrabold text-[#1C4D2B] mt-0.5">${m.correctDetail}</div>
                            </div>
                        `;
                    }
                }).join('');
            }
        }

        function retryMistakes() {
            if (sessionMistakes.length === 0) return;
            if (activeMode === 'assembly') {
                const itemsToRetry = sessionMistakes.map(m => m.item);
                startGame(itemsToRetry);
            } else if (activeMode === 'uhc') {
                const tasksToRetry = sessionMistakes.map(m => m.task);
                startUhcGame(tasksToRetry);
            } else if (activeMode === 'timers') {
                const timersToRetry = sessionMistakes.map(m => m.item);
                startTimersGame(timersToRetry);
            }
        }

        function restartCurrentMode() {
            if (activeMode === 'assembly') startGame();
            else if (activeMode === 'uhc') startUhcGame();
            else if (activeMode === 'timers') startTimersGame();
        }
    </script>
</body>
</html>
