<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Вкусно — и точка | Кухня TMA</title>
    <!-- Подключаем Telegram WebApp SDK для корректной работы в Telegram Mini Apps -->
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --tg-bg: #F7F4F0;
            --tg-card: #FFFFFF;
            --tg-brand-green: #1C4D2B;
            --tg-brand-green-dark: #153c21;
            --tg-brand-orange: #E84E0F;
        }

        html, body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overscroll-behavior: none;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        /* Контейнер строго под мобильный портрет 9:16 в Telegram Mini Apps */
        .tma-shell {
            width: 100%;
            max-width: 430px;
            height: 100dvh;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            position: relative;
            overflow: hidden;
        }

        @keyframes popIn {
            0% { transform: scale(0.95); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-5px); }
            40%, 80% { transform: translateX(5px); }
        }

        .animate-pop {
            animation: popIn 0.2s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
        }

        .animate-shake {
            animation: shake 0.35s ease-in-out;
        }

        /* Аккуратный скролл внутри скролл-зон */
        .tma-scroll {
            overflow-y: auto;
            -webkit-overflow-scrolling: touch;
        }

        .tma-scroll::-webkit-scrollbar {
            width: 4px;
        }

        .tma-scroll::-webkit-scrollbar-thumb {
            background: rgba(120, 113, 108, 0.35);
            border-radius: 9999px;
        }

        /* Темная тема */
        body.dark-theme {
            background-color: #0f1411;
            color: #f3f4f6;
        }

        body.dark-theme .tma-bg {
            background-color: #121815 !important;
        }

        body.dark-theme .bg-white {
            background-color: #1b231f !important;
            border-color: #2c3832 !important;
        }

        body.dark-theme .bg-\[\#F7F4F0\] {
            background-color: #151c18 !important;
            border-color: #2a3630 !important;
        }

        body.dark-theme .bg-stone-100 {
            background-color: #25302a !important;
            border-color: #36453d !important;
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
            border-color: #2c3832 !important;
        }

        body.dark-theme .hover\:bg-stone-50:hover {
            background-color: #222c27 !important;
        }

        body.dark-theme .bg-white\/95 {
            background-color: rgba(27, 35, 31, 0.95) !important;
            color: #f3f4f6 !important;
        }
    </style>
</head>
<body class="bg-[#eae5df] text-stone-900 transition-colors duration-200">

    <!-- Основной 9:16 фрейм приложения -->
    <div class="tma-shell tma-bg bg-[#F7F4F0] shadow-2xl">

        <!-- ВЕРХНЯЯ ПАНЕЛЬ -->
        <header class="bg-[#1C4D2B] text-white shrink-0 z-20 border-b-[3px] border-[#E84E0F]" style="padding-top: env(safe-area-inset-top);">
            <div class="px-3 py-2 flex items-center justify-between gap-2">
                <div class="flex items-center gap-2 min-w-0">
                    <div class="w-8 h-8 rounded-xl bg-[#E84E0F] flex items-center justify-center text-white font-extrabold text-base shadow-sm shrink-0">
                        🍔
                    </div>
                    <div class="min-w-0">
                        <h1 class="font-extrabold text-sm leading-tight tracking-tight text-white truncate">Вкусно — и точка</h1>
                        <p id="header-subtitle" class="text-[10px] text-emerald-200 font-semibold truncate">Тренажёр кухни • TMA</p>
                    </div>
                </div>

                <!-- Счетчик во время игры + Таймер прохождения + Кнопка смены темы -->
                <div class="flex items-center gap-1.5 shrink-0">
                    <div id="stats-bar" class="hidden items-center gap-1 text-xs font-extrabold">
                        <div id="session-stopwatch" class="flex items-center gap-0.5 text-amber-100 bg-white/15 px-1.5 py-0.5 rounded-lg tabular-nums" title="Время прохождения">
                            <span>⏱</span>
                            <span id="stopwatch-value">00:00</span>
                        </div>
                        <div class="flex items-center gap-0.5 text-emerald-950 bg-emerald-100 px-1.5 py-0.5 rounded-lg">
                            <span>✓</span>
                            <span id="score-correct">0</span>
                        </div>
                        <div class="flex items-center gap-0.5 text-rose-950 bg-rose-100 px-1.5 py-0.5 rounded-lg">
                            <span>✕</span>
                            <span id="score-wrong">0</span>
                        </div>
                        <button onclick="exitToTrainerSetup()" class="text-white/90 hover:text-white p-1 rounded-lg hover:bg-white/10 transition" title="К настройкам">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M6 18L18 6M6 6l12 12"></path></svg>
                        </button>
                    </div>

                    <button id="theme-toggle-btn" onclick="toggleTheme()" class="w-7 h-7 rounded-lg bg-white/10 hover:bg-white/20 text-white transition flex items-center justify-center text-sm" title="Светлая / Темная тема">
                        🌙
                    </button>
                </div>
            </div>
        </header>

        <!-- РАБОЧАЯ ОБЛАСТЬ (скроллится только внутри при необходимости) -->
        <main id="main-scroll-area" class="flex-1 tma-scroll px-3 py-2.5 flex flex-col">

            <!-- ========================================================= -->
            <!-- ВКЛАДКА 1: ТРЕНАЖЁР (Единая настройка и запуск всех режимов) -->
            <!-- ========================================================= -->
            <section id="tab-content-trainer" class="flex-1 flex flex-col">

                <!-- ЭКРАН НАСТРОЙКИ ТРЕНАЖЁРА -->
                <div id="trainer-setup-screen" class="flex-1 flex flex-col justify-between gap-2.5 animate-pop">

                    <div class="flex flex-col gap-2.5">
                        <!-- Выбор типа тренажёра -->
                        <div class="bg-white rounded-2xl p-3 border border-stone-200/80 shadow-2xs">
                            <div class="text-[11px] font-extrabold uppercase tracking-wider text-stone-400 mb-2">
                                1. Выберите тренажёр:
                            </div>
                            <div class="grid grid-cols-3 gap-1.5">
                                <button id="setup-mode-assembly" onclick="selectSetupMode('assembly')" class="py-2 px-1.5 rounded-xl border-2 text-center transition flex flex-col items-center gap-0.5 bg-[#1C4D2B] border-[#1C4D2B] text-white shadow-2xs">
                                    <span class="text-base leading-none">🍔</span>
                                    <span class="text-[11px] font-extrabold leading-tight">Сборка</span>
                                </button>
                                <button id="setup-mode-uhc" onclick="selectSetupMode('uhc')" class="py-2 px-1.5 rounded-xl border-2 text-center transition flex flex-col items-center gap-0.5 bg-[#F7F4F0] border-stone-200 text-stone-700 hover:bg-stone-50">
                                    <span class="text-base leading-none">📥</span>
                                    <span class="text-[11px] font-extrabold leading-tight">Лотки UHC</span>
                                </button>
                                <button id="setup-mode-timers" onclick="selectSetupMode('timers')" class="py-2 px-1.5 rounded-xl border-2 text-center transition flex flex-col items-center gap-0.5 bg-[#F7F4F0] border-stone-200 text-stone-700 hover:bg-stone-50">
                                    <span class="text-base leading-none">⏱️</span>
                                    <span class="text-[11px] font-extrabold leading-tight">Таймеры</span>
                                </button>
                            </div>
                        </div>

                        <!-- Параметры для режима СБОРКА -->
                        <div id="setup-panel-assembly" class="flex flex-col gap-2.5">
                            <!-- Направление сборки бургеров -->
                            <div class="bg-white rounded-2xl p-3 border border-stone-200/80 shadow-2xs">
                                <div class="flex items-center justify-between mb-1.5">
                                    <span class="text-[11px] font-extrabold uppercase tracking-wider text-stone-400">2. Направление бургеров:</span>
                                    <span class="text-[10px] font-bold text-[#E84E0F]">Роллы: снизу вверх</span>
                                </div>
                                <div class="grid grid-cols-2 gap-2">
                                    <button id="dir-top-btn" onclick="setBuildDirection('top')" class="py-2 px-2.5 rounded-xl border-2 text-left transition bg-[#1C4D2B] border-[#1C4D2B] text-white">
                                        <div class="text-xs font-extrabold leading-tight">С верхушки ⬇️</div>
                                        <div class="text-[10px] opacity-85">Крышка → пенек</div>
                                    </button>
                                    <button id="dir-bottom-btn" onclick="setBuildDirection('bottom')" class="py-2 px-2.5 rounded-xl border-2 text-left transition bg-[#F7F4F0] border-stone-200 text-stone-700 hover:bg-stone-50">
                                        <div class="text-xs font-extrabold leading-tight">С пенька ⬆️</div>
                                        <div class="text-[10px] opacity-75">Пенек → крышка</div>
                                    </button>
                                </div>
                            </div>

                            <!-- Уровни сложности -->
                            <div class="bg-white rounded-2xl p-3 border border-stone-200/80 shadow-2xs">
                                <div class="flex items-center justify-between mb-1.5">
                                    <span class="text-[11px] font-extrabold uppercase tracking-wider text-stone-400">3. Уровни сложности:</span>
                                    <button onclick="toggleAllLevels()" class="text-[11px] font-extrabold text-[#E84E0F] hover:underline">Все / Сброс</button>
                                </div>
                                <div id="levels-container" class="grid grid-cols-1 gap-1.5">
                                    <!-- Генерируется JS -->
                                </div>
                            </div>
                        </div>

                        <!-- Параметры для режима ЛОТКИ UHC -->
                        <div id="setup-panel-uhc" class="hidden bg-white rounded-2xl p-3.5 border border-stone-200/80 shadow-2xs space-y-2">
                            <div class="flex items-center gap-2">
                                <span class="text-xl">📥</span>
                                <div>
                                    <div class="text-sm font-extrabold text-stone-900">Лотки UHC и количество</div>
                                    <div class="text-[11px] text-stone-500 font-medium">39 вопросов без повторений • 13 позиций</div>
                                </div>
                            </div>
                            <div class="bg-[#F7F4F0] rounded-xl p-2.5 text-xs text-stone-700 space-y-1 border border-stone-200">
                                <div>🟧⬜🩶⬛🟨🟦🟩🟫 — цвет и тип лотков/вставок</div>
                                <div>📦 Максимум штук в лотке и стопке</div>
                                <div>⏱️ Время в UHC (10, 15, 20 мин) и пирожки (90 мин)</div>
                            </div>
                        </div>

                        <!-- Параметры для режима ТАЙМЕРЫ -->
                        <div id="setup-panel-timers" class="hidden bg-white rounded-2xl p-3.5 border border-stone-200/80 shadow-2xs space-y-2">
                            <div class="flex items-center gap-2">
                                <span class="text-xl">⏱️</span>
                                <div>
                                    <div class="text-sm font-extrabold text-stone-900">Таймеры и хранение</div>
                                    <div class="text-[11px] text-stone-500 font-medium">25 карточек без повторений</div>
                                </div>
                            </div>
                            <div class="bg-[#F7F4F0] rounded-xl p-2.5 text-xs text-stone-700 space-y-1 border border-stone-200">
                                <div>🥬🧅🍅 На столе (1 ч) и под столом в холодильнике (6 ч)</div>
                                <div>🧀 Сыры (на столе, под столом, в бадейке), бекон, ростбиф</div>
                                <div>🍅🟡🥣🧴 Дозаторы, пакеты, бутылки, маслины и Черри</div>
                            </div>
                        </div>
                    </div>

                    <!-- Кнопка запуска выбранного тренажёра -->
                    <button id="start-selected-trainer-btn" onclick="launchSelectedTrainer()" class="w-full py-3.5 px-5 bg-[#E84E0F] hover:bg-[#d1430a] active:scale-[0.98] text-white font-extrabold text-sm rounded-2xl shadow-md transition flex items-center justify-center gap-2 mt-2 shrink-0">
                        <span>▶</span>
                        <span id="start-btn-label">ЗАПУСТИТЬ СБОРКУ</span>
                    </button>
                </div>

                <!-- ИГРОВОЙ ЭКРАН: СБОРКА ПО СЛОЯМ -->
                <div id="game-screen" class="hidden flex-1 flex-col justify-between gap-2">
                    <div class="flex flex-col gap-2">
                        <div class="bg-white rounded-2xl border border-stone-200/80 p-3 shadow-2xs">
                            <div class="flex items-center justify-between gap-1.5 mb-1">
                                <div class="flex items-center gap-1.5 flex-wrap">
                                    <span id="item-level-badge" class="px-2 py-0.5 bg-[#1C4D2B] text-white rounded-md text-[10px] font-bold">Уровень 2</span>
                                    <span id="roll-force-badge" class="hidden px-2 py-0.5 bg-amber-100 text-amber-900 rounded-md text-[10px] font-bold">🌯 Снизу вверх</span>
                                </div>
                                <span id="item-progress-text" class="text-[10px] font-extrabold text-[#E84E0F] bg-[#E84E0F]/10 px-2 py-0.5 rounded-md shrink-0">Слой 0 из 5</span>
                            </div>

                            <h2 id="item-title" class="text-lg font-extrabold text-stone-900 leading-tight">Чизбургер</h2>
                            <p id="item-hint" class="text-[11px] text-stone-500 mt-0.5 font-medium leading-snug">Собирайте по порядку</p>

                            <div class="w-full bg-stone-100 h-1.5 rounded-full mt-2 overflow-hidden">
                                <div id="progress-bar" class="bg-[#1C4D2B] h-full transition-all duration-300 w-0"></div>
                            </div>
                        </div>

                        <div class="bg-white rounded-2xl border border-stone-200/80 p-2.5 shadow-2xs">
                            <div class="text-[10px] font-extrabold uppercase tracking-wider text-stone-400 mb-1.5 flex justify-between items-center">
                                <span id="stack-direction-label" class="truncate">Собранные слои:</span>
                                <span id="step-indicator" class="text-[#1C4D2B] shrink-0 ml-1">1-й слой</span>
                            </div>

                            <div id="assembled-stack" class="min-h-[46px] max-h-[19vh] tma-scroll flex flex-col gap-1 p-2 bg-[#F7F4F0] rounded-xl border border-dashed border-stone-300 justify-center">
                                <div id="empty-stack-placeholder" class="text-center text-xs text-stone-400 py-1 font-medium">
                                    Нажимайте на ингредиенты снизу по очереди
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Баннер результата Сборки -->
                    <div id="feedback-banner" class="hidden rounded-2xl p-3.5 text-center shadow-md animate-pop border-2 my-auto">
                        <div id="feedback-icon" class="text-2xl mb-1">✅</div>
                        <h3 id="feedback-title" class="text-lg font-extrabold mb-0.5">ВЕРНО!</h3>
                        <p id="feedback-desc" class="text-xs font-medium opacity-90 mb-2"></p>

                        <div id="correct-recipe-box" class="hidden text-left bg-white/95 text-stone-800 p-2.5 rounded-xl text-[11px] mb-2 border border-rose-200 max-h-[30vh] tma-scroll">
                            <div id="correct-recipe-header" class="font-extrabold text-rose-700 mb-1">Правильный порядок сборки:</div>
                            <ol id="correct-recipe-list" class="list-decimal list-inside space-y-0.5 font-semibold"></ol>
                        </div>

                        <div class="text-[11px] font-bold opacity-75">Следующая позиция через <span id="next-timer">2</span> сек...</div>
                    </div>

                    <!-- Кнопки выбора ингредиентов -->
                    <div id="options-container" class="bg-white rounded-2xl border border-stone-200/80 p-2.5 shadow-2xs">
                        <div class="text-[10px] font-extrabold uppercase tracking-wider text-stone-400 mb-1.5">
                            Выберите следующий слой:
                        </div>
                        <div id="ingredients-grid" class="grid grid-cols-1 gap-1.5"></div>
                    </div>
                </div>

                <!-- ИГРОВОЙ ЭКРАН: ЛОТКИ UHC -->
                <div id="uhc-game-screen" class="hidden flex-1 flex-col justify-between gap-2.5">
                    <div class="bg-white rounded-2xl border border-stone-200/80 p-3.5 shadow-2xs">
                        <div class="flex items-center justify-between gap-1.5 mb-2">
                            <span id="uhc-q-type" class="px-2 py-0.5 bg-[#1C4D2B] text-white rounded-md text-[10px] font-bold">Какой лоток?</span>
                            <span class="text-[10px] font-extrabold text-[#E84E0F] bg-[#E84E0F]/10 px-2 py-0.5 rounded-md">UHC</span>
                        </div>

                        <div class="flex items-center gap-3">
                            <div id="uhc-product-emoji" class="w-11 h-11 rounded-xl bg-[#F7F4F0] border border-stone-200 flex items-center justify-center text-2xl shrink-0">
                                🥩
                            </div>
                            <div class="min-w-0">
                                <h2 id="uhc-product-name" class="text-lg font-extrabold text-stone-900 leading-tight truncate">Котлета 10:1</h2>
                                <p id="uhc-question-text" class="text-xs font-semibold text-stone-600 mt-0.5 leading-snug">Выберите подходящий лоток:</p>
                            </div>
                        </div>
                    </div>

                    <!-- Баннер результата UHC -->
                    <div id="uhc-feedback-banner" class="hidden rounded-2xl p-3.5 text-center shadow-md animate-pop border-2 my-auto">
                        <div id="uhc-feedback-icon" class="text-2xl mb-1">✅</div>
                        <h3 id="uhc-feedback-title" class="text-lg font-extrabold mb-0.5">ВЕРНО!</h3>
                        <p id="uhc-feedback-desc" class="text-xs font-medium opacity-90 mb-2"></p>
                        <div id="uhc-full-card" class="text-left bg-white/95 text-stone-800 p-2.5 rounded-xl text-[11px] mb-2 border border-stone-200 space-y-0.5 font-semibold"></div>
                        <div class="text-[11px] font-bold opacity-75">Следующий вопрос через <span id="uhc-next-timer">2</span> сек...</div>
                    </div>

                    <!-- Варианты ответа UHC -->
                    <div id="uhc-options-container" class="bg-white rounded-2xl border border-stone-200/80 p-2.5 shadow-2xs">
                        <div class="text-[10px] font-extrabold uppercase tracking-wider text-stone-400 mb-1.5">
                            Выберите правильный вариант:
                        </div>
                        <div id="uhc-options-grid" class="grid grid-cols-1 gap-1.5"></div>
                    </div>
                </div>

                <!-- ИГРОВОЙ ЭКРАН: ТАЙМЕРЫ -->
                <div id="timers-game-screen" class="hidden flex-1 flex-col justify-between gap-2.5">
                    <div class="bg-white rounded-2xl border border-stone-200/80 p-3.5 shadow-2xs">
                        <div class="flex items-center justify-between gap-1.5 mb-2">
                            <span id="timer-location-badge" class="px-2 py-0.5 bg-[#1C4D2B] text-white rounded-md text-[10px] font-bold">На столе</span>
                            <span class="text-[10px] font-extrabold text-[#E84E0F] bg-[#E84E0F]/10 px-2 py-0.5 rounded-md shrink-0">Таймер</span>
                        </div>

                        <div class="flex items-center gap-3">
                            <div id="timer-product-emoji" class="w-11 h-11 rounded-xl bg-[#F7F4F0] border border-stone-200 flex items-center justify-center text-2xl shrink-0">
                                🥬
                            </div>
                            <div class="min-w-0">
                                <h2 id="timer-product-name" class="text-lg font-extrabold text-stone-900 leading-tight truncate">Салат крупный</h2>
                                <p id="timer-question-text" class="text-xs font-semibold text-stone-600 mt-0.5 leading-snug">Сколько хранится?</p>
                            </div>
                        </div>
                    </div>

                    <!-- Баннер результата Таймеров -->
                    <div id="timer-feedback-banner" class="hidden rounded-2xl p-3.5 text-center shadow-md animate-pop border-2 my-auto">
                        <div id="timer-feedback-icon" class="text-2xl mb-1">✅</div>
                        <h3 id="timer-feedback-title" class="text-lg font-extrabold mb-0.5">ВЕРНО!</h3>
                        <p id="timer-feedback-desc" class="text-xs font-medium opacity-90 mb-2"></p>
                        <div class="text-[11px] font-bold opacity-75">Следующий продукт через <span id="timer-next-timer">2</span> сек...</div>
                    </div>

                    <!-- Варианты ответа Таймеров -->
                    <div id="timer-options-container" class="bg-white rounded-2xl border border-stone-200/80 p-2.5 shadow-2xs">
                        <div class="text-[10px] font-extrabold uppercase tracking-wider text-stone-400 mb-1.5">
                            Выберите правильный таймер:
                        </div>
                        <div id="timer-options-grid" class="grid grid-cols-2 gap-1.5"></div>
                    </div>
                </div>

                <!-- ЭКРАН ИТОГОВ И ОШИБОК -->
                <div id="summary-screen" class="hidden bg-white rounded-3xl shadow-md border border-stone-200/80 p-4 animate-pop my-auto">
                    <div class="text-center mb-3">
                        <div id="summary-icon" class="text-3xl mb-0.5">🏆</div>
                        <span class="inline-block px-2.5 py-0.5 bg-[#1C4D2B]/10 text-[#1C4D2B] rounded-full text-[10px] font-extrabold uppercase tracking-wider mb-1">Сессия завершена</span>
                        <h2 id="summary-title" class="text-lg font-extrabold text-stone-900">Отличный результат!</h2>
                        <p id="summary-subtitle" class="text-stone-600 text-xs mt-0.5">Все позиции пройдены без повторений.</p>
                    </div>

                    <div class="grid grid-cols-2 gap-2 mb-3">
                        <div class="p-2.5 rounded-2xl bg-emerald-50 border border-emerald-200 text-center">
                            <div class="text-xl font-extrabold text-emerald-700" id="summary-correct-count">0</div>
                            <div class="text-[10px] font-bold text-emerald-900 uppercase">Верно</div>
                        </div>
                        <div class="p-2.5 rounded-2xl bg-rose-50 border border-rose-200 text-center">
                            <div class="text-xl font-extrabold text-rose-700" id="summary-wrong-count">0</div>
                            <div class="text-[10px] font-bold text-rose-900 uppercase">Ошибок</div>
                        </div>
                    </div>

                    <div class="mb-3 px-3 py-2 rounded-2xl bg-[#F7F4F0] border border-stone-200 flex items-center justify-between text-xs">
                        <span class="font-bold text-stone-600">⏱ Время прохождения:</span>
                        <span id="summary-elapsed-time" class="font-extrabold text-[#1C4D2B] tabular-nums">00:00</span>
                    </div>

                    <div id="summary-mistakes-wrapper" class="mb-3">
                        <div class="text-[11px] font-extrabold text-stone-800 uppercase tracking-wider mb-1.5 flex items-center gap-1">
                            <span>⚠️</span>
                            <span>Ошибки в этой сессии:</span>
                        </div>
                        <div id="summary-mistakes-list" class="space-y-2 max-h-[30vh] tma-scroll pr-0.5"></div>
                    </div>

                    <div id="summary-perfect-box" class="hidden p-3 rounded-2xl bg-[#F7F4F0] border border-stone-200 text-center mb-3">
                        <div class="text-xs font-extrabold text-[#1C4D2B]">Ни одной ошибки! 🌟</div>
                        <div class="text-[11px] text-stone-600 mt-0.5">Отличное знание стандартов кухни.</div>
                    </div>

                    <div class="flex flex-col gap-2">
                        <button id="retry-mistakes-btn" onclick="retryMistakes()" class="hidden w-full py-3 px-4 bg-[#E84E0F] hover:bg-[#d1430a] text-white font-extrabold text-xs rounded-2xl shadow-sm transition flex items-center justify-center gap-1.5">
                            <span>🔁</span>
                            <span>Повторить только ошибки</span>
                        </button>
                        <div class="grid grid-cols-2 gap-2">
                            <button onclick="restartCurrentMode()" class="py-2.5 px-3 bg-[#1C4D2B] hover:bg-[#153c21] text-white font-extrabold text-xs rounded-2xl transition flex items-center justify-center gap-1">
                                <span>▶</span>
                                <span>Заново</span>
                            </button>
                            <button onclick="exitToTrainerSetup()" class="py-2.5 px-3 bg-stone-100 hover:bg-stone-200 text-stone-800 font-extrabold text-xs rounded-2xl transition flex items-center justify-center">
                                Настройки
                            </button>
                        </div>
                    </div>
                </div>

            </section>

            <!-- ========================================================= -->
            <!-- ВКЛАДКА 2: СПРАВОЧНИК ПО КУХНЕ (Сборка, Таймеры, Лотки) -->
            <!-- ========================================================= -->
            <section id="tab-content-handbook" class="hidden flex-1 flex-col gap-2.5 animate-pop">

                <!-- Переключатель разделов внутри Справочника -->
                <div class="bg-white rounded-2xl p-1.5 border border-stone-200/80 grid grid-cols-3 gap-1 shrink-0 shadow-2xs">
                    <button id="hb-subtab-assembly" onclick="switchHandbookSubtab('assembly')" class="py-2 px-1.5 rounded-xl text-[11px] font-extrabold transition flex items-center justify-center gap-1 bg-[#1C4D2B] text-white">
                        <span>🍔</span>
                        <span>Сборка</span>
                    </button>
                    <button id="hb-subtab-timers" onclick="switchHandbookSubtab('timers')" class="py-2 px-1.5 rounded-xl text-[11px] font-extrabold transition flex items-center justify-center gap-1 text-stone-700 hover:bg-stone-50">
                        <span>⏱️</span>
                        <span>Таймеры</span>
                    </button>
                    <button id="hb-subtab-uhc" onclick="switchHandbookSubtab('uhc')" class="py-2 px-1.5 rounded-xl text-[11px] font-extrabold transition flex items-center justify-center gap-1 text-stone-700 hover:bg-stone-50">
                        <span>📥</span>
                        <span>Лотки</span>
                    </button>
                </div>

                <!-- Подраздел 1: Сборка бургеров, роллов, салатов и боксов -->
                <div id="hb-panel-assembly" class="space-y-2 pb-2">
                    <div class="bg-white rounded-2xl p-3 border border-stone-200/80 text-xs space-y-1.5 shadow-2xs">
                        <div class="font-extrabold text-[#1C4D2B] text-sm">📌 Основные правила сборки:</div>
                        <div class="text-stone-700">• <b>Бургеры:</b> собираются по слоям (от пенька к верхушке или от верхушки к пеньку).</div>
                        <div class="text-stone-700">• <b>Роллы:</b> всегда собираются снизу вверх (от тортильи к начинке).</div>
                        <div class="text-stone-700">• <b>Соусы и кетчуп:</b> прямой кетчуп — 10 мл; косое нажатие кетчупа (Гранд, Двойной Гранд, Гранд де Люкс) — 15 мл; горчица — 0.6 мл.</div>
                        <div class="text-stone-700">• <b>Салат:</b> мелкая нарезка (14 г или 20 г) и крупная нарезка (28 г в бургерах/роллах, 50 г в салатах).</div>
                    </div>

                    <div id="handbook-menu-cards" class="space-y-2">
                        <!-- Карточки позиций меню генерируются JS -->
                    </div>
                </div>

                <!-- Подраздел 2: Таймеры и сроки хранения -->
                <div id="hb-panel-timers" class="hidden space-y-1.5 pb-2">
                    <div id="handbook-timers-cards" class="space-y-1.5">
                        <!-- Карточки таймеров генерируются JS -->
                    </div>
                </div>

                <!-- Подраздел 3: Лотки UHC и фритюр -->
                <div id="hb-panel-uhc" class="hidden space-y-2 pb-2">
                    <div class="bg-white rounded-2xl p-3 border border-stone-200/80 text-xs space-y-1 shadow-2xs">
                        <div class="font-extrabold text-[#1C4D2B] text-sm">📥 Правила UHC и фритюра:</div>
                        <div class="text-stone-700">• Новую партию нельзя смешивать со старой в одном лотке.</div>
                        <div class="text-stone-700">• Рыбное филе укладывается в лоток в один ряд.</div>
                        <div class="text-stone-700">• Пирожки: остывание 20 мин, таймер 90 мин, принцип «Первым пришел — первым ушел».</div>
                    </div>
                    <div id="handbook-uhc-cards" class="space-y-2">
                        <!-- Карточки лотков UHC генерируются JS -->
                    </div>
                </div>

            </section>

        </main>

        <!-- НИЖНЯЯ НАВИГАЦИЯ TELEGRAM MINI APP (2 главные вкладки: Тренажёр и Справочник) -->
        <nav class="bg-white border-t border-stone-200 shrink-0 z-20 shadow-[0_-4px_12px_rgba(0,0,0,0.04)]" style="padding-bottom: env(safe-area-inset-bottom);">
            <div class="grid grid-cols-2 px-2 py-1.5 gap-2">
                <button id="bottom-nav-trainer" onclick="switchMainTab('trainer')" class="py-2 px-3 rounded-2xl flex items-center justify-center gap-2 font-extrabold text-xs transition bg-[#1C4D2B] text-white shadow-2xs">
                    <span class="text-base leading-none">🎮</span>
                    <span>Тренажёр</span>
                </button>
                <button id="bottom-nav-handbook" onclick="switchMainTab('handbook')" class="py-2 px-3 rounded-2xl flex items-center justify-center gap-2 font-extrabold text-xs transition text-stone-600 hover:bg-stone-100">
                    <span class="text-base leading-none">📖</span>
                    <span>Справочник</span>
                </button>
            </div>
        </nav>

    </div>

    <script>
        // Инициализация Telegram WebApp SDK (если открыто внутри Telegram)
        const tg = window.Telegram && window.Telegram.WebApp ? window.Telegram.WebApp : null;
        if (tg) {
            tg.ready();
            tg.expand();
            if (tg.setHeaderColor) {
                tg.setHeaderColor('#1C4D2B');
            }
        }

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

        // База позиций меню (24 позиции по 5 уровням)
        const MENU_ITEMS = [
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
            { level: 1, title: 'Ур. 1: Боксы и салаты', desc: '7 поз. • 3-4 слоя' },
            { level: 2, title: 'Ур. 2: Базовые бургеры', desc: '6 поз. • 5-7 слоёв' },
            { level: 3, title: 'Ур. 3: Роллы', desc: '3 поз. • снизу вверх' },
            { level: 4, title: 'Ур. 4: Многослойные бургеры', desc: '8 поз. • 8-10 слоёв' },
            { level: 5, title: 'Ур. 5: Экспертный уровень', desc: '3 поз. • 11-13 слоёв' }
        ];

        const UHC_ITEMS = [
            { id: 'uhc-10-1', emoji: '🥩', name: 'Котлета 10:1', tray: 'Янтарный глубокий', trayColorEmoji: '🟧', time: '10 минут', maxTotal: '12 шт. (в стопке по 4 шт.)', temp: '75 °C' },
            { id: 'uhc-4-1', emoji: '🥩', name: 'Котлета 4:1', tray: 'Белый глубокий', trayColorEmoji: '⬜', time: '10 минут', maxTotal: '4 шт. (в стопке по 1 шт.)', temp: '75 °C' },
            { id: 'uhc-3-1', emoji: '🥩', name: 'Котлета 3:1', tray: 'Серый глубокий', trayColorEmoji: '🩶', time: '15 минут', maxTotal: '4 шт. (в стопке по 2 шт.)', temp: '75 °C' },
            { id: 'uhc-spicy', emoji: '🍗', name: 'Котлета Пикантная', tray: 'Черный мелкий с метал. вставкой', trayColorEmoji: '⬛', time: '20 минут', maxTotal: '6 шт. (в стопке по 1 шт.)', temp: '93 °C' },
            { id: 'uhc-nuggets', emoji: '🍗', name: 'Наггетсы', tray: 'Янтарный широкий с метал. вставкой', trayColorEmoji: '🟧', time: '20 минут', maxTotal: '50 шт. (1 пакет)', temp: '93 °C' },
            { id: 'uhc-wings', emoji: '🍖', name: 'Куриные Крылья', tray: 'Желтый с метал. вставкой', trayColorEmoji: '🟨', time: '20 минут', maxTotal: '16–17 шт.', temp: '93 °C' },
            { id: 'uhc-strips', emoji: '🍗', name: 'Куриные Стрипсы', tray: 'Янтарный мелкий с метал. вставкой и желтой клипсой', trayColorEmoji: '🟧', time: '20 минут', maxTotal: '16–17 шт.', temp: '93 °C' },
            { id: 'uhc-breast', emoji: '🍗', name: 'Куриная грудка', tray: 'Янтарный мелкий с метал. вставкой', trayColorEmoji: '🟧', time: '20 минут', maxTotal: '5 шт. (в стопке по 1 шт.)', temp: '93 °C' },
            { id: 'uhc-cheese-snack', emoji: '🧀', name: 'Сырный продукт', tray: 'Зеленый мелкий с метал. вставкой', trayColorEmoji: '🟩', time: '20 минут', maxTotal: '1 сливс', temp: '93 °C' },
            { id: 'uhc-fish', emoji: '🐟', name: 'Рыбное Филе', tray: 'Синий мелкий с метал. вставкой', trayColorEmoji: '🟦', time: '20 минут', maxTotal: '8 шт. (в один ряд, по 1 в стопке)', temp: '93 °C' },
            { id: 'uhc-chickenburger', emoji: '🍔', name: 'Котлета Чикенбургер', tray: 'Белый мелкий с метал. вставкой', trayColorEmoji: '⬜', time: '20 минут', maxTotal: '7 шт. (в стопке по 1 шт.)', temp: '93 °C' },
            { id: 'uhc-shrimp', emoji: '🦐', name: 'Креветки', tray: 'Янтарный мелкий с метал. вставкой и синей клипсой', trayColorEmoji: '🟧', time: '20 минут', maxTotal: '35 шт.', temp: '93 °C' },
            { id: 'uhc-pies', emoji: '🥧', name: 'Пирожки (в шкафу на прилавке)', tray: 'Поднос с тостерной бумагой / шкаф для пирогов', trayColorEmoji: '🟫', time: '90 минут (остывание 20 мин)', maxTotal: 'По принципу FIFO', temp: 'Шкаф для пирогов' }
        ];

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

        // Состояние приложения
        let activeMainTab = 'trainer'; // 'trainer' | 'handbook'
        let selectedSetupMode = 'assembly'; // 'assembly' | 'uhc' | 'timers'
        let activeGameMode = 'assembly';
        let selectedLevels = new Set([1, 2, 3, 4, 5]);
        let buildDirection = 'top';
        let effectiveDirection = 'top';
        let currentItem = null;
        let targetLayers = [];
        let currentStepIndex = 0;
        let currentOptions = [];
        let scoreCorrect = 0;
        let scoreWrong = 0;
        let isLocked = false;
        let nextRoundTimeout = null;
        let timerInterval = null;
        let stopwatchInterval = null;
        let sessionStartTime = null;
        let elapsedSeconds = 0;

        let assemblyQueue = [];
        let assemblyTotalCount = 0;
        let uhcQueue = [];
        let uhcTotalCount = 0;
        let timersQueue = [];
        let timersTotalCount = 0;
        let sessionMistakes = [];

        // Форматирование секунд в MM:SS
        function formatDuration(totalSec) {
            const safeSec = Math.max(0, Math.floor(totalSec));
            const mins = Math.floor(safeSec / 60);
            const secs = safeSec % 60;
            return `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`;
        }

        // Запуск и остановка секундомера сессии
        function startSessionStopwatch() {
            stopSessionStopwatch();
            elapsedSeconds = 0;
            sessionStartTime = Date.now();
            document.getElementById('stopwatch-value').textContent = '00:00';
            stopwatchInterval = setInterval(() => {
                elapsedSeconds = Math.floor((Date.now() - sessionStartTime) / 1000);
                document.getElementById('stopwatch-value').textContent = formatDuration(elapsedSeconds);
            }, 250);
        }

        function stopSessionStopwatch() {
            if (stopwatchInterval) {
                clearInterval(stopwatchInterval);
                stopwatchInterval = null;
            }
            if (sessionStartTime !== null) {
                elapsedSeconds = Math.floor((Date.now() - sessionStartTime) / 1000);
                document.getElementById('stopwatch-value').textContent = formatDuration(elapsedSeconds);
            }
        }

        // Переключение главных вкладок внизу экрана (Тренажёр / Справочник)
        function switchMainTab(tab) {
            activeMainTab = tab;
            const trainerTab = document.getElementById('tab-content-trainer');
            const handbookTab = document.getElementById('tab-content-handbook');
            const navTrainer = document.getElementById('bottom-nav-trainer');
            const navHandbook = document.getElementById('bottom-nav-handbook');

            if (tab === 'trainer') {
                trainerTab.classList.remove('hidden');
                handbookTab.classList.add('hidden');
                navTrainer.className = 'py-2 px-3 rounded-2xl flex items-center justify-center gap-2 font-extrabold text-xs transition bg-[#1C4D2B] text-white shadow-2xs';
                navHandbook.className = 'py-2 px-3 rounded-2xl flex items-center justify-center gap-2 font-extrabold text-xs transition text-stone-600 hover:bg-stone-100';
                document.getElementById('header-subtitle').textContent = 'Тренажёр кухни • TMA';
            } else {
                clearTimers();
                stopSessionStopwatch();
                trainerTab.classList.add('hidden');
                handbookTab.classList.remove('hidden');
                navHandbook.className = 'py-2 px-3 rounded-2xl flex items-center justify-center gap-2 font-extrabold text-xs transition bg-[#1C4D2B] text-white shadow-2xs';
                navTrainer.className = 'py-2 px-3 rounded-2xl flex items-center justify-center gap-2 font-extrabold text-xs transition text-stone-600 hover:bg-stone-100';
                document.getElementById('header-subtitle').textContent = 'Справочник по стандартам кухни';
            }
            document.getElementById('main-scroll-area').scrollTop = 0;
        }

        // Переключение подразделов внутри Справочника
        function switchHandbookSubtab(subtab) {
            const buttons = {
                assembly: document.getElementById('hb-subtab-assembly'),
                timers: document.getElementById('hb-subtab-timers'),
                uhc: document.getElementById('hb-subtab-uhc')
            };

            Object.keys(buttons).forEach(k => {
                if (k === subtab) {
                    buttons[k].className = 'py-2 px-1.5 rounded-xl text-[11px] font-extrabold transition flex items-center justify-center gap-1 bg-[#1C4D2B] text-white';
                } else {
                    buttons[k].className = 'py-2 px-1.5 rounded-xl text-[11px] font-extrabold transition flex items-center justify-center gap-1 text-stone-700 hover:bg-stone-50';
                }
            });

            document.getElementById('hb-panel-assembly').classList.toggle('hidden', subtab !== 'assembly');
            document.getElementById('hb-panel-timers').classList.toggle('hidden', subtab !== 'timers');
            document.getElementById('hb-panel-uhc').classList.toggle('hidden', subtab !== 'uhc');
        }

        // Выбор режима на экране настройки тренажёра
        function selectSetupMode(mode) {
            selectedSetupMode = mode;

            const modes = ['assembly', 'uhc', 'timers'];
            modes.forEach(m => {
                const btn = document.getElementById(`setup-mode-${m}`);
                const panel = document.getElementById(`setup-panel-${m}`);
                if (m === mode) {
                    btn.className = 'py-2 px-1.5 rounded-xl border-2 text-center transition flex flex-col items-center gap-0.5 bg-[#1C4D2B] border-[#1C4D2B] text-white shadow-2xs';
                    panel.classList.remove('hidden');
                } else {
                    btn.className = 'py-2 px-1.5 rounded-xl border-2 text-center transition flex flex-col items-center gap-0.5 bg-[#F7F4F0] border-stone-200 text-stone-700 hover:bg-stone-50';
                    panel.classList.add('hidden');
                }
            });

            const btnLabel = document.getElementById('start-btn-label');
            if (mode === 'assembly') btnLabel.textContent = 'ЗАПУСТИТЬ СБОРКУ';
            else if (mode === 'uhc') btnLabel.textContent = 'ЗАПУСТИТЬ ЛОТКИ UHC';
            else btnLabel.textContent = 'ЗАПУСТИТЬ ТАЙМЕРЫ';
        }

        function launchSelectedTrainer() {
            if (selectedSetupMode === 'assembly') startGame();
            else if (selectedSetupMode === 'uhc') startUhcGame();
            else startTimersGame();
        }

        function exitToTrainerSetup() {
            clearTimers();
            stopSessionStopwatch();
            document.getElementById('stats-bar').classList.add('hidden');
            document.getElementById('summary-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.remove('flex');
            document.getElementById('uhc-game-screen').classList.add('hidden');
            document.getElementById('uhc-game-screen').classList.remove('flex');
            document.getElementById('timers-game-screen').classList.add('hidden');
            document.getElementById('timers-game-screen').classList.remove('flex');
            document.getElementById('trainer-setup-screen').classList.remove('hidden');
        }

        function setBuildDirection(dir) {
            buildDirection = dir;
            const topBtn = document.getElementById('dir-top-btn');
            const bottomBtn = document.getElementById('dir-bottom-btn');

            if (dir === 'top') {
                topBtn.className = 'py-2 px-2.5 rounded-xl border-2 text-left transition bg-[#1C4D2B] border-[#1C4D2B] text-white';
                bottomBtn.className = 'py-2 px-2.5 rounded-xl border-2 text-left transition bg-[#F7F4F0] border-stone-200 text-stone-700 hover:bg-stone-50';
            } else {
                bottomBtn.className = 'py-2 px-2.5 rounded-xl border-2 text-left transition bg-[#1C4D2B] border-[#1C4D2B] text-white';
                topBtn.className = 'py-2 px-2.5 rounded-xl border-2 text-left transition bg-[#F7F4F0] border-stone-200 text-stone-700 hover:bg-stone-50';
            }
        }

        function initLevelsSetup() {
            const container = document.getElementById('levels-container');
            container.innerHTML = '';

            LEVELS_INFO.forEach(lvl => {
                const isChecked = selectedLevels.has(lvl.level);
                const card = document.createElement('div');
                card.className = `py-2 px-2.5 rounded-xl border-2 cursor-pointer transition flex items-center justify-between gap-2 ${
                    isChecked ? 'bg-[#1C4D2B]/5 border-[#1C4D2B]' : 'bg-[#F7F4F0] border-stone-200 hover:bg-stone-50'
                }`;
                card.onclick = () => toggleLevel(lvl.level);

                card.innerHTML = `
                    <div class="flex items-center gap-2 min-w-0">
                        <div class="w-4 h-4 rounded flex items-center justify-center border-2 shrink-0 ${
                            isChecked ? 'bg-[#1C4D2B] border-[#1C4D2B] text-white' : 'border-stone-300 bg-white'
                        }">
                            ${isChecked ? '<svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7"></path></svg>' : ''}
                        </div>
                        <span class="text-xs font-extrabold text-stone-800 truncate">${lvl.title}</span>
                    </div>
                    <span class="text-[10px] text-stone-500 font-semibold shrink-0">${lvl.desc}</span>
                `;
                container.appendChild(card);
            });
        }

        function toggleLevel(level) {
            if (selectedLevels.has(level)) {
                if (selectedLevels.size > 1) selectedLevels.delete(level);
            } else {
                selectedLevels.add(level);
            }
            initLevelsSetup();
        }

        function toggleAllLevels() {
            if (selectedLevels.size === 5) selectedLevels = new Set([2]);
            else selectedLevels = new Set([1, 2, 3, 4, 5]);
            initLevelsSetup();
        }

        function clearTimers() {
            if (nextRoundTimeout) clearTimeout(nextRoundTimeout);
            if (timerInterval) clearInterval(timerInterval);
        }

        function shuffleArray(array) {
            const arr = [...array];
            for (let i = arr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [arr[i], arr[j]] = [arr[j], arr[i]];
            }
            return arr;
        }

        function updateScoreUI() {
            document.getElementById('score-correct').textContent = scoreCorrect;
            document.getElementById('score-wrong').textContent = scoreWrong;
        }

        // =========================================================
        // ЛОГИКА ТРЕНАЖЁРА: СБОРКА ПО СЛОЯМ
        // =========================================================
        function startGame(customItems = null) {
            activeGameMode = 'assembly';
            scoreCorrect = 0;
            scoreWrong = 0;
            sessionMistakes = [];
            updateScoreUI();
            startSessionStopwatch();

            const pool = customItems || MENU_ITEMS.filter(item => selectedLevels.has(item.level));
            assemblyQueue = shuffleArray(pool);
            assemblyTotalCount = assemblyQueue.length;

            document.getElementById('summary-screen').classList.add('hidden');
            document.getElementById('trainer-setup-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.remove('hidden');
            document.getElementById('game-screen').classList.add('flex');
            document.getElementById('stats-bar').classList.remove('hidden');
            document.getElementById('stats-bar').classList.add('flex');

            loadNextItem();
        }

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
            effectiveDirection = currentItem.isRoll ? 'bottom' : buildDirection;

            targetLayers = effectiveDirection === 'top'
                ? [...currentItem.layers].reverse()
                : [...currentItem.layers];

            const rawOptions = targetLayers.map((layerText, index) => ({
                uid: `opt-${index}-${Math.random().toString(36).substr(2, 5)}`,
                text: layerText,
                used: false
            }));

            currentOptions = shuffleArray(rawOptions);

            document.getElementById('feedback-banner').classList.add('hidden');
            document.getElementById('correct-recipe-box').classList.add('hidden');
            document.getElementById('options-container').classList.remove('hidden');

            document.getElementById('item-level-badge').textContent = `Ур. ${currentItem.level} • ${currentNumber}/${assemblyTotalCount}`;
            document.getElementById('item-title').textContent = currentItem.name;
            document.getElementById('item-hint').textContent = currentItem.hint;

            const rollBadge = document.getElementById('roll-force-badge');
            rollBadge.classList.toggle('hidden', !currentItem.isRoll);

            const stackContainer = document.getElementById('assembled-stack');
            const stackLabel = document.getElementById('stack-direction-label');
            if (effectiveDirection === 'top') {
                stackLabel.textContent = 'Собранные (с верхушки ⬇️):';
                stackContainer.classList.remove('flex-col-reverse');
                stackContainer.classList.add('flex-col');
            } else {
                stackLabel.textContent = currentItem.isRoll ? 'Ролл (снизу вверх ⬆️):' : 'Собранные (с пенька ⬆️):';
                stackContainer.classList.remove('flex-col');
                stackContainer.classList.add('flex-col-reverse');
            }

            updateProgressUI();
            renderAssembledStack();
            renderOptionsGrid();
        }

        function updateProgressUI() {
            const total = targetLayers.length;
            const pct = Math.round((currentStepIndex / total) * 100);
            document.getElementById('progress-bar').style.width = `${pct}%`;
            document.getElementById('item-progress-text').textContent = `Слой ${currentStepIndex} из ${total}`;
            document.getElementById('step-indicator').textContent = currentStepIndex < total ? `${currentStepIndex + 1}-й слой` : 'Готово!';
        }

        function renderAssembledStack() {
            const stackContainer = document.getElementById('assembled-stack');
            stackContainer.innerHTML = '';

            if (currentStepIndex === 0) {
                stackContainer.innerHTML = `<div class="text-center text-xs text-stone-400 py-1 font-medium">Нажимайте на ингредиенты снизу по очереди</div>`;
                return;
            }

            for (let i = 0; i < currentStepIndex; i++) {
                const layerText = targetLayers[i];
                const emoji = getIngredientEmoji(layerText);
                const badge = document.createElement('div');
                badge.className = 'bg-white border border-[#1C4D2B]/30 text-stone-900 px-2.5 py-1.5 rounded-xl text-xs font-bold flex items-center justify-between animate-pop';
                badge.innerHTML = `
                    <div class="flex items-center gap-2 min-w-0">
                        <span class="w-4 h-4 rounded-full bg-[#1C4D2B] text-white text-[10px] flex items-center justify-center font-extrabold shrink-0">${i + 1}</span>
                        <span class="text-sm leading-none shrink-0">${emoji}</span>
                        <span class="truncate">${layerText}</span>
                    </div>
                    <span class="text-[#1C4D2B] text-xs font-extrabold shrink-0">✓</span>
                `;
                stackContainer.appendChild(badge);
            }
        }

        function renderOptionsGrid() {
            const grid = document.getElementById('ingredients-grid');
            grid.innerHTML = '';

            currentOptions.forEach(opt => {
                const btn = document.createElement('button');
                btn.disabled = opt.used || isLocked;
                const emoji = getIngredientEmoji(opt.text);

                if (opt.used) {
                    btn.className = 'py-2 px-2.5 rounded-xl border border-stone-200 bg-stone-100 text-stone-400 text-left text-xs font-semibold line-through opacity-45 cursor-not-allowed flex items-center gap-2';
                } else {
                    btn.className = 'py-2 px-2.5 rounded-xl border-2 border-stone-200 bg-white hover:border-[#E84E0F] active:scale-[0.98] text-stone-800 text-left text-xs font-bold transition cursor-pointer flex items-center justify-between gap-2';
                }

                btn.innerHTML = `
                    <div class="flex items-center gap-2 min-w-0">
                        <span class="text-base leading-none shrink-0">${emoji}</span>
                        <span class="leading-snug">${opt.text}</span>
                    </div>
                    ${!opt.used ? '<span class="text-stone-300 text-sm font-bold leading-none shrink-0">+</span>' : ''}
                `;

                btn.onclick = () => handleOptionClick(opt);
                grid.appendChild(btn);
            });
        }

        function handleOptionClick(selectedOption) {
            if (isLocked || selectedOption.used) return;
            const expectedLayerText = targetLayers[currentStepIndex];

            if (selectedOption.text === expectedLayerText) {
                selectedOption.used = true;
                currentStepIndex++;
                updateProgressUI();
                renderAssembledStack();
                renderOptionsGrid();

                if (currentStepIndex === targetLayers.length) {
                    handleRoundComplete(true);
                }
            } else {
                handleRoundComplete(false, selectedOption.text, expectedLayerText);
            }
        }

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

            document.getElementById('options-container').classList.add('hidden');
            banner.classList.remove('hidden', 'bg-emerald-50', 'border-[#1C4D2B]', 'text-emerald-950', 'bg-rose-50', 'border-rose-400', 'text-rose-950', 'animate-shake');

            let delaySeconds = 2;

            if (isSuccess) {
                scoreCorrect++;
                updateScoreUI();
                banner.classList.add('bg-emerald-50', 'border-[#1C4D2B]', 'text-emerald-950');
                icon.textContent = '🎉';
                title.textContent = 'ВЕРНО!';
                desc.textContent = `«${currentItem.name}» собрана верно!`;
                recipeBox.classList.add('hidden');
            } else {
                scoreWrong++;
                updateScoreUI();

                sessionMistakes.push({
                    mode: 'assembly',
                    item: currentItem,
                    title: `🍔 ${currentItem.name}`,
                    subtitle: `Ур. ${currentItem.level}`,
                    wrongDetail: `Слой ${currentStepIndex + 1}: выбрано «${wrongChoice}» вместо «${expectedChoice}»`,
                    layers: [...targetLayers]
                });

                banner.classList.add('bg-rose-50', 'border-rose-400', 'text-rose-950', 'animate-shake');
                icon.textContent = '❌';
                title.textContent = 'НЕ ВЕРНО!';
                desc.innerHTML = `Выбрано: <span class="underline font-extrabold">${wrongChoice}</span>.<br>Нужно: <span class="font-extrabold">${expectedChoice}</span>.`;

                recipeHeader.textContent = effectiveDirection === 'top'
                    ? 'Правильный порядок (с верхушки ⬇️):'
                    : (currentItem.isRoll ? 'Ролл (снизу вверх ⬆️):' : 'Правильный порядок (с пенька ⬆️):');

                recipeList.innerHTML = targetLayers.map(layer => `<li>${getIngredientEmoji(layer)} ${layer}</li>`).join('');
                recipeBox.classList.remove('hidden');
                delaySeconds = 3;
            }

            let remaining = delaySeconds;
            const isLast = assemblyQueue.length === 0;
            const timerParent = document.getElementById('next-timer').parentElement;
            timerParent.innerHTML = isLast
                ? `Итоги через <span id="next-timer">${remaining}</span> сек...`
                : `Следующая позиция через <span id="next-timer">${remaining}</span> сек...`;

            timerInterval = setInterval(() => {
                remaining--;
                if (remaining > 0) {
                    const el = document.getElementById('next-timer');
                    if (el) el.textContent = remaining;
                }
            }, 1000);

            nextRoundTimeout = setTimeout(loadNextItem, delaySeconds * 1000);
        }

        // =========================================================
        // ЛОГИКА ТРЕНАЖЁРА: ЛОТКИ UHC
        // =========================================================
        function buildAllUhcTasks() {
            const tasks = [];
            ['tray', 'maxTotal', 'time'].forEach(qType => {
                UHC_ITEMS.forEach(item => tasks.push({ item, qType }));
            });
            return tasks;
        }

        function startUhcGame(customTasks = null) {
            activeGameMode = 'uhc';
            scoreCorrect = 0;
            scoreWrong = 0;
            sessionMistakes = [];
            updateScoreUI();
            startSessionStopwatch();

            uhcQueue = shuffleArray(customTasks || buildAllUhcTasks());
            uhcTotalCount = uhcQueue.length;

            document.getElementById('summary-screen').classList.add('hidden');
            document.getElementById('trainer-setup-screen').classList.add('hidden');
            document.getElementById('uhc-game-screen').classList.remove('hidden');
            document.getElementById('uhc-game-screen').classList.add('flex');
            document.getElementById('stats-bar').classList.remove('hidden');
            document.getElementById('stats-bar').classList.add('flex');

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
                qBadge = `📥 Лоток • ${currentNum}/${uhcTotalCount}`;
                qText = 'В какой лоток выкладывается продукт?';
                correctAnswer = `${item.trayColorEmoji} ${item.tray}`;
                const all = [...new Set(UHC_ITEMS.map(x => `${x.trayColorEmoji} ${x.tray}`))];
                distractors = shuffleArray(all.filter(t => t !== correctAnswer)).slice(0, 3);
            } else if (qType === 'maxTotal') {
                qBadge = `🔢 Максимум • ${currentNum}/${uhcTotalCount}`;
                qText = 'Сколько максимум штук в лотке?';
                correctAnswer = `📦 ${item.maxTotal}`;
                const all = [...new Set(UHC_ITEMS.map(x => `📦 ${x.maxTotal}`))];
                distractors = shuffleArray(all.filter(c => c !== correctAnswer)).slice(0, 3);
            } else {
                qBadge = `⏱️ Таймер UHC • ${currentNum}/${uhcTotalCount}`;
                qText = 'Сколько хранится готовый продукт?';
                correctAnswer = `⏱️ ${item.time}`;
                const all = [...new Set(UHC_ITEMS.map(x => `⏱️ ${x.time}`))];
                distractors = shuffleArray(all.filter(t => t !== correctAnswer)).slice(0, 3);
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
                btn.className = 'p-3 rounded-xl border-2 border-stone-200 bg-white hover:border-[#E84E0F] active:scale-[0.98] text-stone-800 text-left text-xs font-bold transition cursor-pointer flex items-center justify-between gap-2';
                btn.innerHTML = `<span>${optText}</span><span class="text-stone-300 font-bold shrink-0">➔</span>`;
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
                desc.textContent = `Правильно: ${correct}`;
            } else {
                scoreWrong++;
                updateScoreUI();
                const qLabel = task.qType === 'tray' ? 'Выбор лотка' : (task.qType === 'maxTotal' ? 'Максимум штук' : 'Время хранения');
                sessionMistakes.push({
                    mode: 'uhc',
                    task,
                    title: `${item.emoji} ${item.name}`,
                    subtitle: qLabel,
                    wrongDetail: `Ответ: ${chosen}`,
                    correctDetail: `Верно: ${correct}`
                });
                banner.classList.add('bg-rose-50', 'border-rose-400', 'text-rose-950', 'animate-shake');
                icon.textContent = '❌';
                title.textContent = 'НЕ ВЕРНО!';
                desc.innerHTML = `Выбрано: <span class="underline font-extrabold">${chosen}</span>.<br>Верно: <span class="font-extrabold">${correct}</span>`;
                delay = 3;
            }

            fullCard.innerHTML = `
                <div>${item.emoji} <b>${item.name}</b></div>
                <div>${item.trayColorEmoji} Лоток: <b>${item.tray}</b></div>
                <div>📦 Макс.: <b>${item.maxTotal}</b></div>
                <div>⏱️ Срок: <b>${item.time}</b> (${item.temp})</div>
            `;

            let rem = delay;
            const isLast = uhcQueue.length === 0;
            const timerParent = document.getElementById('uhc-next-timer').parentElement;
            timerParent.innerHTML = isLast
                ? `Итоги через <span id="uhc-next-timer">${rem}</span> сек...`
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
        // ЛОГИКА ТРЕНАЖЁРА: ТАЙМЕРЫ
        // =========================================================
        function startTimersGame(customItems = null) {
            activeGameMode = 'timers';
            scoreCorrect = 0;
            scoreWrong = 0;
            sessionMistakes = [];
            updateScoreUI();
            startSessionStopwatch();

            timersQueue = shuffleArray(customItems || TIMER_ITEMS);
            timersTotalCount = timersQueue.length;

            document.getElementById('summary-screen').classList.add('hidden');
            document.getElementById('trainer-setup-screen').classList.add('hidden');
            document.getElementById('timers-game-screen').classList.remove('hidden');
            document.getElementById('timers-game-screen').classList.add('flex');
            document.getElementById('stats-bar').classList.remove('hidden');
            document.getElementById('stats-bar').classList.add('flex');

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

            document.getElementById('timer-location-badge').textContent = `📍 ${item.location} • ${currentNum}/${timersTotalCount}`;
            document.getElementById('timer-product-emoji').textContent = item.emoji;
            document.getElementById('timer-product-name').textContent = item.name;
            document.getElementById('timer-question-text').textContent = `Условие: ${item.location}. Какой таймер?`;

            const grid = document.getElementById('timer-options-grid');
            grid.innerHTML = '';

            options.forEach(optTime => {
                const btn = document.createElement('button');
                btn.className = 'p-3 rounded-xl border-2 border-stone-200 bg-white hover:border-[#E84E0F] active:scale-[0.98] text-stone-800 text-center text-sm font-extrabold transition cursor-pointer flex items-center justify-center gap-1.5';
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
                    item,
                    title: `${item.emoji} ${item.name}`,
                    subtitle: item.location,
                    wrongDetail: `Ответ: ${chosen}`,
                    correctDetail: `Верный таймер: ${item.answer}`
                });
                banner.classList.add('bg-rose-50', 'border-rose-400', 'text-rose-950', 'animate-shake');
                icon.textContent = '❌';
                title.textContent = 'НЕ ВЕРНО!';
                desc.innerHTML = `Выбрано: <span class="underline font-extrabold">${chosen}</span>.<br>${item.emoji} <b>${item.name}</b> (${item.location}): <span class="font-extrabold">${item.answer}</span>`;
                delay = 3;
            }

            let rem = delay;
            const isLast = timersQueue.length === 0;
            const timerParent = document.getElementById('timer-next-timer').parentElement;
            timerParent.innerHTML = isLast
                ? `Итоги через <span id="timer-next-timer">${rem}</span> сек...`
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
        // ЭКРАН ИТОГОВ И РАБОТА НАД ОШИБКАМИ
        // =========================================================
        function showSessionSummary() {
            clearTimers();
            stopSessionStopwatch();

            document.getElementById('game-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.remove('flex');
            document.getElementById('uhc-game-screen').classList.add('hidden');
            document.getElementById('uhc-game-screen').classList.remove('flex');
            document.getElementById('timers-game-screen').classList.add('hidden');
            document.getElementById('timers-game-screen').classList.remove('flex');

            document.getElementById('summary-screen').classList.remove('hidden');
            document.getElementById('summary-correct-count').textContent = scoreCorrect;
            document.getElementById('summary-wrong-count').textContent = scoreWrong;
            document.getElementById('summary-elapsed-time').textContent = formatDuration(elapsedSeconds);
            const mistakesList = document.getElementById('summary-mistakes-list');
            const perfectBox = document.getElementById('summary-perfect-box');
            const retryBtn = document.getElementById('retry-mistakes-btn');
            const summaryIcon = document.getElementById('summary-icon');
            const summaryTitle = document.getElementById('summary-title');
            const summarySubtitle = document.getElementById('summary-subtitle');

            if (sessionMistakes.length === 0) {
                summaryIcon.textContent = '🏆';
                summaryTitle.textContent = 'Идеальный результат!';
                summarySubtitle.textContent = 'Все позиции пройдены без единой ошибки.';
                mistakesWrapper.classList.add('hidden');
                perfectBox.classList.remove('hidden');
                retryBtn.classList.add('hidden');
            } else {
                summaryIcon.textContent = '📊';
                summaryTitle.textContent = 'Сессия завершена';
                summarySubtitle.textContent = `Пройдено: ${scoreCorrect + scoreWrong}. Разбор ошибок:`;
                mistakesWrapper.classList.remove('hidden');
                perfectBox.classList.add('hidden');
                retryBtn.classList.remove('hidden');

                mistakesList.innerHTML = sessionMistakes.map((m, idx) => {
                    if (m.mode === 'assembly') {
                        const layersHtml = m.layers.map(l => `<li>${getIngredientEmoji(l)} ${l}</li>`).join('');
                        return `
                            <div class="p-3 rounded-2xl bg-[#F7F4F0] border border-stone-200 text-left">
                                <div class="flex items-center justify-between gap-2 mb-1">
                                    <span class="font-extrabold text-stone-900 text-xs">${idx + 1}. ${m.title}</span>
                                    <span class="text-[10px] font-bold px-1.5 py-0.5 bg-rose-100 text-rose-800 rounded">${m.subtitle}</span>
                                </div>
                                <div class="text-[11px] font-bold text-rose-700 mb-1.5">${m.wrongDetail}</div>
                                <div class="bg-white p-2 rounded-xl border border-stone-200 text-[11px] text-stone-700">
                                    <div class="font-extrabold text-[#1C4D2B] mb-0.5">Правильный порядок:</div>
                                    <ol class="list-decimal list-inside space-y-0.5 font-semibold">${layersHtml}</ol>
                                </div>
                            </div>
                        `;
                    }
                    return `
                        <div class="p-3 rounded-2xl bg-[#F7F4F0] border border-stone-200 text-left">
                            <div class="flex items-center justify-between gap-2 mb-0.5">
                                <span class="font-extrabold text-stone-900 text-xs">${idx + 1}. ${m.title}</span>
                                <span class="text-[10px] font-bold px-1.5 py-0.5 bg-stone-200 text-stone-700 rounded">${m.subtitle}</span>
                            </div>
                            <div class="text-[11px] font-bold text-rose-700">${m.wrongDetail}</div>
                            <div class="text-[11px] font-extrabold text-[#1C4D2B] mt-0.5">${m.correctDetail}</div>
                        </div>
                    `;
                }).join('');
            }
        }

        function retryMistakes() {
            if (sessionMistakes.length === 0) return;
            if (activeGameMode === 'assembly') startGame(sessionMistakes.map(m => m.item));
            else if (activeGameMode === 'uhc') startUhcGame(sessionMistakes.map(m => m.task));
            else if (activeGameMode === 'timers') startTimersGame(sessionMistakes.map(m => m.item));
        }

        function restartCurrentMode() {
            if (activeGameMode === 'assembly') startGame();
            else if (activeGameMode === 'uhc') startUhcGame();
            else if (activeGameMode === 'timers') startTimersGame();
        }

        // Заполнение раздела Справочник
        function initHandbook() {
            const menuCards = document.getElementById('handbook-menu-cards');
            menuCards.innerHTML = MENU_ITEMS.map(item => {
                const layersList = item.layers.map((l, i) => `<li>${getIngredientEmoji(l)} ${l}</li>`).join('');
                const dirNote = item.isRoll ? ' • только снизу вверх' : '';
                return `
                    <div class="bg-white rounded-2xl p-3 border border-stone-200/80 shadow-2xs">
                        <div class="flex items-center justify-between gap-2 mb-1">
                            <span class="font-extrabold text-stone-900 text-xs">${item.name}</span>
                            <span class="text-[10px] font-bold px-2 py-0.5 rounded-md bg-[#1C4D2B]/10 text-[#1C4D2B]">Ур. ${item.level}${dirNote}</span>
                        </div>
                        <div class="text-[11px] text-stone-500 mb-1.5">${item.hint}</div>
                        <ol class="list-decimal list-inside text-[11px] text-stone-700 font-semibold space-y-0.5 bg-[#F7F4F0] p-2 rounded-xl border border-stone-200/70">
                            ${layersList}
                        </ol>
                    </div>
                `;
            }).join('');

            const timerCards = document.getElementById('handbook-timers-cards');
            timerCards.innerHTML = TIMER_ITEMS.map(t => `
                <div class="bg-white rounded-xl px-3 py-2 border border-stone-200/80 flex items-center justify-between gap-2 shadow-2xs">
                    <div class="flex items-center gap-2 min-w-0">
                        <span class="text-base shrink-0">${t.emoji}</span>
                        <div class="min-w-0">
                            <div class="text-xs font-extrabold text-stone-900 truncate">${t.name}</div>
                            <div class="text-[10px] text-stone-500 truncate">${t.location}</div>
                        </div>
                    </div>
                    <span class="px-2 py-1 rounded-lg bg-[#E84E0F]/10 text-[#E84E0F] text-[11px] font-extrabold shrink-0">${t.answer}</span>
                </div>
            `).join('');

            const uhcCards = document.getElementById('handbook-uhc-cards');
            uhcCards.innerHTML = UHC_ITEMS.map(u => `
                <div class="bg-white rounded-2xl p-3 border border-stone-200/80 shadow-2xs text-xs space-y-1">
                    <div class="flex items-center justify-between gap-2">
                        <span class="font-extrabold text-stone-900">${u.emoji} ${u.name}</span>
                        <span class="px-2 py-0.5 rounded-md bg-[#1C4D2B] text-white text-[10px] font-bold">⏱️ ${u.time}</span>
                    </div>
                    <div class="text-[11px] text-stone-700">${u.trayColorEmoji} Лоток: <b>${u.tray}</b></div>
                    <div class="text-[11px] text-stone-600">📦 Макс.: <b>${u.maxTotal}</b> • 🌡️ ${u.temp}</div>
                </div>
            `).join('');
        }

        // Светлая / темная тема
        function initTheme() {
            const saved = localStorage.getItem('vit_trainer_theme');
            const preferDark = saved ? saved === 'dark' : (tg && tg.colorScheme === 'dark');
            if (preferDark) {
                document.body.classList.add('dark-theme');
                document.getElementById('theme-toggle-btn').textContent = '☀️';
            }
        }

        function toggleTheme() {
            const isDark = document.body.classList.toggle('dark-theme');
            document.getElementById('theme-toggle-btn').textContent = isDark ? '☀️' : '🌙';
            localStorage.setItem('vit_trainer_theme', isDark ? 'dark' : 'light');
        }

        window.onload = function() {
            initTheme();
            initLevelsSetup();
            initHandbook();
        };
    </script>
</body>
</html>
