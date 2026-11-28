<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Тренажер сборки позиций меню</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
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
    </style>
</head>
<body class="min-h-screen flex flex-col text-slate-800 bg-slate-100">

    <!-- Верхняя панель навигации и статистики -->
    <header class="bg-white shadow-sm sticky top-0 z-20 border-b border-slate-200">
        <div class="max-w-3xl mx-auto px-4 py-3 flex items-center justify-between">
            <div class="flex items-center gap-2.5">
                <div class="w-9 h-9 rounded-xl bg-amber-500 flex items-center justify-center text-white font-extrabold text-xl shadow-sm">
                    🍔
                </div>
                <div>
                    <h1 class="font-bold text-base sm:text-lg leading-tight text-slate-900">Сборка Меню</h1>
                    <p class="text-xs text-slate-500 hidden sm:block">Тренажер технологических карт</p>
                </div>
            </div>

            <!-- Счетчик очков -->
            <div id="stats-bar" class="hidden flex items-center gap-3 sm:gap-4 text-sm font-semibold">
                <div class="flex items-center gap-1 text-emerald-600 bg-emerald-50 px-2.5 py-1 rounded-lg border border-emerald-200">
                    <span>✓</span>
                    <span id="score-correct">0</span>
                </div>
                <div class="flex items-center gap-1 text-rose-600 bg-rose-50 px-2.5 py-1 rounded-lg border border-rose-200">
                    <span>✕</span>
                    <span id="score-wrong">0</span>
                </div>
                <button onclick="showMenu()" class="text-slate-500 hover:text-slate-800 p-1.5 rounded-lg hover:bg-slate-100 transition" title="В меню">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
                </button>
            </div>
        </div>
    </header>

    <!-- Основной контейнер -->
    <main class="flex-1 max-w-3xl w-full mx-auto p-4 flex flex-col justify-center">

        <!-- ЭКРАН 1: Стартовое меню и выбор уровней -->
        <div id="start-screen" class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 sm:p-8 animate-pop">
            <div class="text-center mb-6">
                <span class="inline-block px-3 py-1 bg-amber-100 text-amber-800 rounded-full text-xs font-bold uppercase tracking-wider mb-2">Обучение персонала</span>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mb-2">Тренировка сборки по слоям</h2>
                <p class="text-slate-600 text-sm sm:text-base max-w-lg mx-auto">
                    Нажмите «Играть», чтобы получить случайную позицию. Выбирайте ингредиенты строго по порядку сборки. Одна ошибка — переход к следующей позиции!
                </p>
            </div>

            <!-- Выбор уровней сложности -->
            <div class="mb-6">
                <div class="flex items-center justify-between mb-2.5">
                    <label class="text-sm font-bold text-slate-700">Выберите уровни для тренировки:</label>
                    <button onclick="toggleAllLevels()" class="text-xs font-semibold text-amber-600 hover:text-amber-700">Выбрать все / Сбросить</button>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5" id="levels-container">
                    <!-- Чекбоксы уровней генерируются через JS -->
                </div>
            </div>

            <!-- Направление сборки -->
            <div class="mb-8 bg-slate-50 p-4 rounded-xl border border-slate-200">
                <div class="text-sm font-bold text-slate-800 mb-2.5">Направление сборки:</div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                    <button id="dir-top-btn" onclick="setBuildDirection('top')" class="p-3 rounded-xl border-2 text-left transition flex items-center justify-between bg-amber-50 border-amber-500 text-amber-950 shadow-2xs">
                        <div>
                            <div class="text-sm font-bold">С верхушки (сверху вниз)</div>
                            <div class="text-xs opacity-75">От верхушки ➔ к пеньку</div>
                        </div>
                        <span class="text-lg">⬇️</span>
                    </button>
                    <button id="dir-bottom-btn" onclick="setBuildDirection('bottom')" class="p-3 rounded-xl border-2 text-left transition flex items-center justify-between bg-white border-slate-200 text-slate-600 hover:bg-slate-100">
                        <div>
                            <div class="text-sm font-bold">С пенька (снизу вверх)</div>
                            <div class="text-xs opacity-75">От пенька ➔ к верхушке</div>
                        </div>
                        <span class="text-lg">⬆️</span>
                    </button>
                </div>
            </div>

            <!-- Кнопка Играть -->
            <button onclick="startGame()" class="w-full py-4 px-6 bg-amber-500 hover:bg-amber-600 active:bg-amber-700 text-white font-extrabold text-lg rounded-xl shadow-md hover:shadow-lg transition transform active:scale-[0.99] flex items-center justify-center gap-2">
                <span>▶</span>
                <span>ИГРАТЬ</span>
            </button>
        </div>

        <!-- ЭКРАН 2: Игровой процесс -->
        <div id="game-screen" class="hidden flex-col gap-4">
            
            <!-- Карточка текущей позиции -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-6 relative overflow-hidden">
                <div class="flex items-start justify-between gap-2 mb-1">
                    <span id="item-level-badge" class="px-2.5 py-0.5 bg-slate-100 text-slate-600 rounded-md text-xs font-bold">Уровень 2</span>
                    <span id="item-progress-text" class="text-xs font-bold text-amber-600 bg-amber-50 px-2.5 py-0.5 rounded-md border border-amber-200">Слой 0 из 5</span>
                </div>
                
                <h2 id="item-title" class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">Чизбургер</h2>
                <p id="item-hint" class="text-xs text-slate-500 mt-1">Собирайте по порядку</p>

                <!-- Прогресс-бар сборки -->
                <div class="w-full bg-slate-100 h-2 rounded-full mt-4 overflow-hidden">
                    <div id="progress-bar" class="bg-emerald-500 h-full transition-all duration-300 w-0"></div>
                </div>
            </div>

            <!-- Область собранных слоев (визуальный стек) -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4">
                <div class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-2.5 flex justify-between items-center">
                    <span id="stack-direction-label">Собранные слои (сверху вниз):</span>
                    <span id="step-indicator" class="text-slate-600">Ждем 1-й слой...</span>
                </div>
                
                <div id="assembled-stack" class="min-h-[76px] flex flex-col gap-1.5 p-3 bg-slate-50 rounded-xl border border-dashed border-slate-300 justify-center">
                    <div id="empty-stack-placeholder" class="text-center text-sm text-slate-400 py-2">
                        Нажимайте на ингредиенты снизу в правильном порядке
                    </div>
                </div>
            </div>

            <!-- Плашка уведомления (Верно / Не верно) -->
            <div id="feedback-banner" class="hidden rounded-2xl p-4 sm:p-5 text-center shadow-md animate-pop border">
                <div id="feedback-icon" class="text-3xl mb-1">✅</div>
                <h3 id="feedback-title" class="text-xl font-extrabold mb-1">ВЕРНО!</h3>
                <p id="feedback-desc" class="text-sm font-medium opacity-90 mb-3">Позиция собрана идеально.</p>
                
                <!-- Показ правильного порядка при ошибке -->
                <div id="correct-recipe-box" class="hidden text-left bg-white/90 text-slate-800 p-3 rounded-xl text-xs mb-3 border border-rose-200">
                    <div id="correct-recipe-header" class="font-bold text-rose-700 mb-1.5">Правильный порядок сборки:</div>
                    <ol id="correct-recipe-list" class="list-decimal list-inside space-y-1 font-medium"></ol>
                </div>

                <div class="text-xs font-semibold opacity-75">Следующая позиция через <span id="next-timer">2</span> сек...</div>
            </div>

            <!-- Кнопки выбора ингредиентов (в случайном порядке) -->
            <div id="options-container" class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4">
                <div class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-3">
                    Выберите следующий слой:
                </div>
                <div id="ingredients-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                    <!-- Кнопки ингредиентов генерируются через JS -->
                </div>
            </div>

        </div>

    </main>

    <script>
        // Полная база технологических карт из PDF-пособия (24 позиции по 5 уровням)
        // Порядок в массиве layers: от самого нижнего слоя (пенька/базы) к верхнему (верхушке)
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

            // УРОВЕНЬ 3: Роллы (4-8 слоёв)
            {
                id: 'shrimp-roll',
                level: 3,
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
                name: 'Биг Спешиал Ролл',
                hint: 'Тортилья, соус 2×10 мл, лук 7 г, салат 20 г, 2 помидора, 2 Эмменталя, 2 мяса 10:1',
                layers: [
                    'Тортилья',
                    'Соус Биг Спешиал — 2 нажатия по 10 мл',
                    'Свежий лук — 7 гр.',
                    'Салат мелкой нарезки — 20 гр.',
                    'Помидор — 2 шт.',
                    'Сыр Эмменталь — 2 шт.',
                    'Мясо 10:1 (1-я котлета)',
                    'Мясо 10:1 (2-я котлета)'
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
                    'Мясо 10:1 (нижнее)',
                    'Сыр Чеддер (нижний)',
                    'Мясо 10:1 (верхнее)',
                    'Сыр Чеддер (верхний)',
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
                    'Сыр Чеддер (нижний)',
                    'Мясо 4:1',
                    'Сыр Чеддер (верхний)',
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
                    'Сыр Эмменталь (нижний)',
                    'Мясо 4:1',
                    'Сыр Эмменталь (верхний)',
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
                    'Мясо 4:1 (нижнее)',
                    'Сыр Чеддер (нижний)',
                    'Мясо 4:1 (верхнее)',
                    'Сыр Чеддер (верхний)',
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
                    'Мясо 3:1 (нижнее)',
                    'Сыр Эмменталь — 2 шт.',
                    'Мясо 3:1 (верхнее)',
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
                    'Сыр Чеддер (нижний)',
                    'Мясо 4:1',
                    'Сыр Чеддер (верхний)',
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
                    'Соус Биг Хит — 15 мл (нижний ярус)',
                    'Салат мелкой нарезки — 14 гр. (нижний ярус)',
                    'Маринованные огурцы — 2 шт.',
                    'Мясо 10:1 (нижний ярус)',
                    'Серединка булочки Биг Хит',
                    'Соус Биг Хит — 15 мл (верхний ярус)',
                    'Салат мелкой нарезки — 14 гр. (верхний ярус)',
                    'Сыр Чеддер',
                    'Мясо 10:1 (верхний ярус)',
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
                    'Соус Биг Хит — 15 мл (нижний ярус)',
                    'Салат мелкой нарезки — 14 гр. (нижний ярус)',
                    'Маринованные огурцы — 2 шт.',
                    'Мясо 10:1 (нижний ярус, 1-я котлета)',
                    'Мясо 10:1 (нижний ярус, 2-я котлета)',
                    'Серединка булочки Биг Хит',
                    'Соус Биг Хит — 15 мл (верхний ярус)',
                    'Салат мелкой нарезки — 14 гр. (верхний ярус)',
                    'Сыр Чеддер',
                    'Мясо 10:1 (верхний ярус, 1-я котлета)',
                    'Мясо 10:1 (верхний ярус, 2-я котлета)',
                    'Верхушка булочки Биг Хит'
                ]
            }
        ];

        const LEVELS_INFO = [
            { level: 1, title: 'Уровень 1: Боксы и салаты', desc: '7 позиций • 3-4 компонента' },
            { level: 2, title: 'Уровень 2: Базовые бургеры', desc: '6 позиций • 5-7 слоёв' },
            { level: 3, title: 'Уровень 3: Роллы', desc: '3 позиции • 4-8 слоёв' },
            { level: 4, title: 'Уровень 4: Многослойные бургеры', desc: '8 позиций • 8-10 слоёв' },
            { level: 5, title: 'Уровень 5: Экспертный уровень', desc: '3 позиции • 11-13 слоёв' }
        ];

        // Состояние приложения
        let selectedLevels = new Set([1, 2, 3, 4, 5]);
        let buildDirection = 'top'; // 'top' = с верхушки (сверху вниз), 'bottom' = с пенька (снизу вверх)
        let currentItem = null;
        let targetLayers = []; // слои текущей позиции в нужном порядке сборки
        let currentStepIndex = 0;
        let currentOptions = []; // массив объектов { id, text, used }
        let scoreCorrect = 0;
        let scoreWrong = 0;
        let isLocked = false;
        let nextRoundTimeout = null;
        let timerInterval = null;
        let lastItemId = null;

        // Переключение направления сборки
        function setBuildDirection(dir) {
            buildDirection = dir;
            const topBtn = document.getElementById('dir-top-btn');
            const bottomBtn = document.getElementById('dir-bottom-btn');

            if (dir === 'top') {
                topBtn.className = 'p-3 rounded-xl border-2 text-left transition flex items-center justify-between bg-amber-50 border-amber-500 text-amber-950 shadow-2xs';
                bottomBtn.className = 'p-3 rounded-xl border-2 text-left transition flex items-center justify-between bg-white border-slate-200 text-slate-600 hover:bg-slate-100';
            } else {
                bottomBtn.className = 'p-3 rounded-xl border-2 text-left transition flex items-center justify-between bg-amber-50 border-amber-500 text-amber-950 shadow-2xs';
                topBtn.className = 'p-3 rounded-xl border-2 text-left transition flex items-center justify-between bg-white border-slate-200 text-slate-600 hover:bg-slate-100';
            }
        }

        // Инициализация стартового экрана
        function initStartScreen() {
            const container = document.getElementById('levels-container');
            container.innerHTML = '';

            LEVELS_INFO.forEach(lvl => {
                const isChecked = selectedLevels.has(lvl.level);
                const card = document.createElement('div');
                card.className = `p-3 rounded-xl border cursor-pointer transition flex items-center gap-3 ${
                    isChecked ? 'bg-amber-50/70 border-amber-400 shadow-xs' : 'bg-white border-slate-200 hover:bg-slate-50'
                }`;
                card.onclick = () => toggleLevel(lvl.level);

                card.innerHTML = `
                    <div class="w-5 h-5 rounded flex items-center justify-center border ${
                        isChecked ? 'bg-amber-500 border-amber-500 text-white' : 'border-slate-300 bg-white'
                    }">
                        ${isChecked ? '<svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7"></path></svg>' : ''}
                    </div>
                    <div class="flex-1">
                        <div class="text-sm font-bold text-slate-800 leading-snug">${lvl.title}</div>
                        <div class="text-xs text-slate-500">${lvl.desc}</div>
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
            document.getElementById('game-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.remove('flex');
            document.getElementById('stats-bar').classList.add('hidden');
            document.getElementById('start-screen').classList.remove('hidden');
        }

        function startGame() {
            scoreCorrect = 0;
            scoreWrong = 0;
            updateScoreUI();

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

        // Загрузка случайной позиции из выбранных уровней
        function loadNextItem() {
            clearTimers();
            isLocked = false;
            currentStepIndex = 0;

            const availableItems = MENU_ITEMS.filter(item => selectedLevels.has(item.level));
            let pool = availableItems;
            if (pool.length > 1 && lastItemId) {
                pool = availableItems.filter(item => item.id !== lastItemId);
            }

            currentItem = pool[Math.floor(Math.random() * pool.length)];
            lastItemId = currentItem.id;

            // Формируем целевой массив слоев в зависимости от выбранного направления
            targetLayers = buildDirection === 'top' 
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

            document.getElementById('item-level-badge').textContent = `Уровень ${currentItem.level}`;
            document.getElementById('item-title').textContent = currentItem.name;
            document.getElementById('item-hint').textContent = currentItem.hint;

            // Обновляем подпись и визуальное направление стека
            const stackContainer = document.getElementById('assembled-stack');
            const stackLabel = document.getElementById('stack-direction-label');
            if (buildDirection === 'top') {
                stackLabel.textContent = 'Собранные слои (с верхушки к пеньку):';
                stackContainer.classList.remove('flex-col-reverse');
                stackContainer.classList.add('flex-col');
            } else {
                stackLabel.textContent = 'Собранные слои (от пенька к верхушке):';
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
                    <div class="text-center text-sm text-slate-400 py-2">
                        Нажимайте на ингредиенты снизу в правильном порядке
                    </div>
                `;
                return;
            }

            for (let i = 0; i < currentStepIndex; i++) {
                const layerText = targetLayers[i];
                const badge = document.createElement('div');
                badge.className = 'bg-emerald-50 border border-emerald-200 text-emerald-900 px-3.5 py-2 rounded-xl text-sm font-semibold flex items-center justify-between shadow-2xs animate-pop';
                badge.innerHTML = `
                    <div class="flex items-center gap-2">
                        <span class="w-5 h-5 rounded-full bg-emerald-500 text-white text-xs flex items-center justify-center font-bold">${i + 1}</span>
                        <span>${layerText}</span>
                    </div>
                    <span class="text-emerald-600 text-xs font-bold">✓</span>
                `;
                stackContainer.appendChild(badge);
            }
        }

        // Отрисовка кнопок выбора в рандомном порядке
        function renderOptionsGrid() {
            const grid = document.getElementById('ingredients-grid');
            grid.innerHTML = '';

            currentOptions.forEach(opt => {
                const btn = document.createElement('button');
                btn.disabled = opt.used || isLocked;
                
                if (opt.used) {
                    btn.className = 'p-3.5 rounded-xl border border-slate-200 bg-slate-100 text-slate-400 text-left text-sm font-medium line-through opacity-50 cursor-not-allowed transition';
                } else {
                    btn.className = 'p-3.5 rounded-xl border-2 border-slate-200 bg-white hover:border-amber-400 hover:bg-amber-50/40 active:scale-[0.98] text-slate-800 text-left text-sm font-semibold shadow-2xs transition cursor-pointer flex items-center justify-between gap-2';
                }

                btn.innerHTML = `
                    <span>${opt.text}</span>
                    ${!opt.used ? '<span class="text-slate-300 text-lg leading-none">+</span>' : ''}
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
            banner.classList.remove('hidden', 'bg-emerald-50', 'border-emerald-300', 'text-emerald-900', 'bg-rose-50', 'border-rose-300', 'text-rose-900', 'animate-shake');

            let delaySeconds = 2;

            if (isSuccess) {
                scoreCorrect++;
                updateScoreUI();

                banner.classList.add('bg-emerald-50', 'border-emerald-300', 'text-emerald-900');
                icon.textContent = '🎉';
                title.textContent = 'ВЕРНО!';
                desc.textContent = `Позиция «${currentItem.name}» собрана идеально по стандарту!`;
                recipeBox.classList.add('hidden');
                delaySeconds = 2;
            } else {
                scoreWrong++;
                updateScoreUI();

                banner.classList.add('bg-rose-50', 'border-rose-300', 'text-rose-900', 'animate-shake');
                icon.textContent = '❌';
                title.textContent = 'НЕ ВЕРНО!';
                desc.innerHTML = `Вы нажали: <span class="underline font-bold">${wrongChoice}</span>.<br>Нужно было: <span class="font-bold">${expectedChoice}</span>.`;

                // Показываем полный правильный состав в выбранном направлении
                recipeHeader.textContent = buildDirection === 'top' 
                    ? 'Правильный порядок сборки (с верхушки к пеньку):' 
                    : 'Правильный порядок сборки (от пенька к верхушке):';

                recipeList.innerHTML = '';
                targetLayers.forEach(layer => {
                    const li = document.createElement('li');
                    li.textContent = layer;
                    recipeList.appendChild(li);
                });
                recipeBox.classList.remove('hidden');
                delaySeconds = 4; // Чуть больше времени при ошибке, чтобы успеть прочитать правильный состав
            }

            // Обратный отсчет до следующей позиции
            let remaining = delaySeconds;
            document.getElementById('next-timer').textContent = remaining;

            timerInterval = setInterval(() => {
                remaining--;
                if (remaining > 0) {
                    document.getElementById('next-timer').textContent = remaining;
                }
            }, 1000);

            nextRoundTimeout = setTimeout(() => {
                loadNextItem();
            }, delaySeconds * 1000);
        }

        // Запуск инициализации при загрузке
        window.onload = function() {
            initStartScreen();
        };
    </script>
</body>
</html>
