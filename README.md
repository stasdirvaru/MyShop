<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Fresh Market MD</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #27ae60;
            --accent: #f1c40f;
            --dark: #2c3e50;
            --light: #f8f9fa;
            --shadow: 0 4px 15px rgba(0,0,0,0.08);
        }

        body { 
            font-family: 'Montserrat', sans-serif; 
            margin: 0; 
            background-color: #f0f2f5; 
            color: var(--dark);
            padding-bottom: 160px; /* Место для корзины */
        }

        /* Шапка с градиентом */
        header { 
            background: linear-gradient(135deg, #2ecc71, #27ae60); 
            color: white; 
            padding: 20px 15px 30px 15px; 
            border-bottom-left-radius: 20px;
            border-bottom-right-radius: 20px;
            box-shadow: var(--shadow);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        h1 { margin: 0; font-size: 22px; font-weight: 700; }
        .subtitle { font-size: 13px; opacity: 0.9; margin-top: 5px; display: block;}

        /* Поиск и фильтры */
        .controls-area {
            margin-top: -20px;
            padding: 0 15px;
        }

        .search-box {
            width: 100%;
            padding: 12px 20px;
            border: none;
            border-radius: 30px;
            box-shadow: var(--shadow);
            font-size: 16px;
            outline: none;
            box-sizing: border-box; /* Важно для отступов */
        }

        .categories {
            display: flex;
            gap: 10px;
            overflow-x: auto;
            padding: 15px 5px;
            scrollbar-width: none; /* Скрыть скроллбар */
        }
        
        .cat-btn {
            background: white;
            border: 1px solid #ddd;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 14px;
            white-space: nowrap;
            cursor: pointer;
            transition: 0.3s;
        }
        
        .cat-btn.active {
            background: var(--dark);
            color: white;
            border-color: var(--dark);
        }

        /* Сетка товаров */
        .grid {
            display: grid;
            grid-template-columns: 1fr 1fr; /* Две колонки */
            gap: 12px;
            padding: 15px;
        }

        .card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: var(--shadow);
            display: flex;
            flex-direction: column;
            position: relative;
        }

        .card-img {
            width: 100%;
            height: 120px;
            object-fit: cover;
        }

        .card-body {
            padding: 10px;
            flex-grow: 1;
        }

        .card h3 {
            margin: 0;
            font-size: 15px;
            font-weight: 600;
            line-height: 1.2;
        }

        .price {
            color: var(--primary);
            font-weight: 700;
            font-size: 15px;
            margin: 5px 0;
            display: block;
        }

        /* Управление весом */
        .weight-control {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #f8f9fa;
            border-radius: 10px;
            margin-top: 8px;
            padding: 2px;
        }

        .btn-qty {
            width: 30px;
            height: 30px;
            background: white;
            border: none;
            border-radius: 8px;
            font-weight: bold;
            color: var(--primary);
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            cursor: pointer;
        }

        .current-weight {
            font-size: 13px;
            font-weight: 600;
        }

        /* Нижняя панель */
        .bottom-panel {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background: white;
            box-shadow: 0 -5px 20px rgba(0,0,0,0.1);
            padding: 15px 20px;
            box-sizing: border-box;
            border-top-left-radius: 20px;
            border-top-right-radius: 20px;
            z-index: 200;
        }

        .address-input {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 8px;
            margin-bottom: 10px;
            font-family: inherit;
            box-sizing: border-box;
        }

        .total-info {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }

        .order-btn {
            width: 100%;
            background: #25D366; /* Цвет WhatsApp */
            color: white;
            border: none;
            padding: 15px;
            border-radius: 12px;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }
    </style>
</head>
<body>

<header>
    <h1>🇲🇩 Fresh Market</h1>
    <span class="subtitle">Свежие продукты с доставкой</span>
</header>

<div class="controls-area">
    <input type="text" class="search-box" placeholder="🔍 Найти продукт..." oninput="filterProducts(this.value)">
    
    <div class="categories">
        <button class="cat-btn active" onclick="filterCat('all', this)">Все</button>
        <button class="cat-btn" onclick="filterCat('fruit', this)">Фрукты</button>
        <button class="cat-btn" onclick="filterCat('veg', this)">Овощи</button>
        <button class="cat-btn" onclick="filterCat('green', this)">Зелень</button>
    </div>
</div>

<div class="grid" id="product-grid">
    </div>

<div class="bottom-panel">
    <input type="text" id="address" class="address-input" placeholder="📍 Адрес доставки (Улица, Дом)">
    
    <div class="total-info">
        <span style="color:#777">Итого:</span>
        <strong style="font-size: 20px; color: var(--dark);" id="total-sum">0 MDL</strong>
    </div>
    
    <button class="order-btn" onclick="sendOrder()">
        <svg width="20" height="20" fill="white" viewBox="0 0 24 24"><path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946.003-6.556 5.338-11.891 11.893-11.891 3.181.001 6.167 1.24 8.413 3.488 2.245 2.248 3.481 5.236 3.48 8.414-.003 6.557-5.338 11.892-11.893 11.892-1.99-.001-3.951-.5-5.688-1.448l-6.305 1.654zm6.597-3.807c1.676.995 3.276 1.591 5.392 1.592 5.448 0 9.886-4.434 9.889-9.885.002-5.462-4.415-9.89-9.881-9.892-5.452 0-9.887 4.434-9.889 9.884-.001 2.225.651 3.891 1.746 5.634l-.999 3.648 3.742-.981zm11.387-5.464c-.074-.124-.272-.198-.57-.347-.297-.149-1.758-.868-2.031-.967-.272-.099-.47-.149-.669.149-.198.297-.768.967-.941 1.165-.173.198-.347.223-.644.074-.297-.149-1.255-.462-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.297-.347.446-.521.151-.172.2-.296.3-.495.099-.198.05-.372-.025-.521-.075-.148-.669-1.611-.916-2.206-.242-.579-.487-.501-.669-.51l-.57-.01c-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.463 1.065 2.876 1.213 3.074.149.198 2.095 3.2 5.076 4.487.709.306 1.263.489 1.694.626.712.226 1.36.194 1.872.118.571-.085 1.758-.719 2.006-1.413.248-.695.248-1.29.173-1.414z"/></svg>
        Заказать в WhatsApp
    </button>
</div>

<script>
    // --- НАСТРОЙКИ МАГАЗИНА ---
    const MY_PHONE = "37360000000"; // <-- ВПИШИ СВОЙ НОМЕР ЗДЕСЬ

    // База товаров (Unsplash Images)
    const products = [
        { id: 1, cat: 'fruit', name: "Яблоки Гала", price: 12, img: "https://images.unsplash.com/photo-1570913149827-d2ac84cf6077?w=400" },
        { id: 2, cat: 'fruit', name: "Бананы", price: 32, img: "https://images.unsplash.com/photo-1571771894821-ad990241274d?w=400" },
        { id: 3, cat: 'fruit', name: "Апельсины", price: 28, img: "https://images.unsplash.com/photo-1547514354-083e3b1b6572?w=400" },
        { id: 4, cat: 'fruit', name: "Лимоны", price: 35, img: "https://images.unsplash.com/photo-1582090716494-1948466b1c88?w=400" },
        { id: 5, cat: 'fruit', name: "Виноград", price: 45, img: "https://images.unsplash.com/photo-1537640538966-79f369b41e8f?w=400" },
        
        { id: 6, cat: 'veg', name: "Помидоры", price: 38, img: "https://images.unsplash.com/photo-1592924357228-91a4daadcfea?w=400" },
        { id: 7, cat: 'veg', name: "Огурцы", price: 42, img: "https://images.unsplash.com/photo-1449300079323-02e209d9d02f?w=400" },
        { id: 8, cat: 'veg', name: "Перец сл.", price: 55, img: "https://images.unsplash.com/photo-1563565375-f3fdf5a6c47c?w=400" },
        { id: 9, cat: 'veg', name: "Картофель", price: 14, img: "https://images.unsplash.com/photo-1518977676601-b53f82aba655?w=400" },
        { id: 10, cat: 'veg', name: "Морковь", price: 12, img: "https://images.unsplash.com/photo-1598170845058-32b9d6a5da37?w=400" },
        { id: 11, cat: 'veg', name: "Лук репч.", price: 11, img: "https://images.unsplash.com/photo-1618512496248-a07fe83aa8cb?w=400" },

        { id: 12, cat: 'green', name: "Укроп (пуч.)", price: 8, img: "https://images.unsplash.com/photo-1627485937980-221c88ac04f9?w=400" },
        { id: 13, cat: 'green', name: "Петрушка", price: 8, img: "https://images.unsplash.com/photo-1627485937980-221c88ac04f9?w=400" },
        { id: 14, cat: 'green', name: "Лук зеленый", price: 10, img: "https://images.unsplash.com/photo-1618512496248-a07fe83aa8cb?w=400" },
    ];

    let cart = {}; 
    let activeCat = 'all';

    // Отрисовка
    function render(searchTerm = '') {
        const grid = document.getElementById('product-grid');
        grid.innerHTML = '';

        const filtered = products.filter(p => {
            const matchCat = activeCat === 'all' || p.cat === activeCat;
            const matchSearch = p.name.toLowerCase().includes(searchTerm.toLowerCase());
            return matchCat && matchSearch;
        });

        if (filtered.length === 0) {
            grid.innerHTML = '<p style="grid-column: 1/-1; text-align:center; padding:20px; color:#888">Ничего не найдено 😔</p>';
            return;
        }

        filtered.forEach(p => {
            const w = cart[p.id] || 0;
            const card = `
                <div class="card">
                    <img src="${p.img}" class="card-img" alt="${p.name}">
                    <div class="card-body">
                        <h3>${p.name}</h3>
                        <span class="price">${p.price} MDL</span>
                        
                        <div class="weight-control">
                            <button class="btn-qty" onclick="changeWeight(${p.id}, -0.5)">−</button>
                            <span class="current-weight" id="w-${p.id}">${w > 0 ? w + ' кг' : '0'}</span>
                            <button class="btn-qty" onclick="changeWeight(${p.id}, 0.5)">+</button>
                        </div>
                    </div>
                </div>
            `;
            grid.innerHTML += card;
        });
    }

    // Логика корзины
    function changeWeight(id, delta) {
        if (!cart[id]) cart[id] = 0;
        cart[id] = Math.max(0, cart[id] + delta);
        if (cart[id] === 0) delete cart[id];

        // Обновляем только текст веса в карточке (чтобы не перерисовывать всё)
        const wEl = document.getElementById(`w-${id}`);
        if (wEl) wEl.innerText = cart[id] > 0 ? cart[id] + ' кг' : '0';
        
        calcTotal();
    }

    function calcTotal() {
        let sum = 0;
        for (let id in cart) {
            const p = products.find(prod => prod.id == id);
            sum += p.price * cart[id];
        }
        document.getElementById('total-sum').innerText = sum.toFixed(2) + " MDL";
    }

    // Фильтры
    function filterCat(cat, btn) {
        activeCat = cat;
        // Смена кнопок
        document.querySelectorAll('.cat-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        // Очистка поиска
        document.querySelector('.search-box').value = '';
        render();
    }

    function filterProducts(val) {
        render(val);
    }

    // Отправка
    function sendOrder() {
        const address = document.getElementById('address').value;
        if (Object.keys(cart).length === 0) return alert("Корзина пуста! Выберите продукты.");
        
        let msg = "👋 Здравствуйте! Хочу заказать:\n\n";
        let total = 0;

        for (let id in cart) {
            const p = products.find(prod => prod.id == id);
            const sum = p.price * cart[id];
            total += sum;
            msg += `🔹 ${p.name}: ${cart[id]} кг (${sum} MDL)\n`;
        }

        msg += `\n💰 *Итого: ${total} MDL*`;
        
        if (address) {
            msg += `\n📍 *Адрес:* ${address}`;
        } else {
            msg += `\n📍 *Адрес:* (Клиент не указал)`;
        }

        const link = `https://wa.me/${MY_PHONE}?text=${encodeURIComponent(msg)}`;
        window.open(link, '_blank');
    }

    // Запуск
    render();

</script>

</body>
</html>
