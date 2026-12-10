<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GOLOSINA Y BEBIDAS AGUILAR - Catálogo</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700;800&display=swap');
        body { font-family: 'Poppins', sans-serif; }
        .cart-scroll::-webkit-scrollbar { width: 6px; }
        .cart-scroll::-webkit-scrollbar-thumb { background-color: #cbd5e1; border-radius: 10px; }
    </style>
</head>
<body class="bg-amber-50 text-gray-800">

    <!-- Navbar -->
    <header class="bg-gradient-to-r from-orange-500 via-red-500 to-pink-600 text-white sticky top-0 z-40 shadow-lg">
        <div class="max-w-6xl mx-auto px-4 py-4 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <i class="fa-solid fa-candy-cane text-3xl text-yellow-300"></i>
                <div>
                    <h1 class="text-xl md:text-2xl font-extrabold tracking-tight">GOLOSINA Y BEBIDAS AGUILAR</h1>
                    <p class="text-xs text-orange-100">Chiverías, Golosinas y Bebidas Frías</p>
                </div>
            </div>
            
            <button onclick="toggleCart()" class="relative bg-white text-red-600 font-bold px-4 py-2 rounded-full shadow-md hover:bg-yellow-300 hover:text-gray-900 transition flex items-center space-x-2">
                <i class="fa-solid fa-cart-shopping"></i>
                <span class="hidden sm:inline">Mi Pedido</span>
                <span id="cart-count" class="bg-red-600 text-white text-xs font-extrabold px-2 py-0.5 rounded-full">0</span>
            </button>
        </div>
    </header>

    <!-- Banner Principal -->
    <section class="bg-orange-100 border-b border-orange-200 py-8 px-4 text-center">
        <div class="max-w-3xl mx-auto">
            <span class="bg-orange-500 text-white text-xs font-bold px-3 py-1 rounded-full uppercase tracking-wider">Entregas Rápidas</span>
            <h2 class="text-3xl md:text-4xl font-extrabold text-gray-900 mt-3">¿Antojo de algo rico? ¡Pídelo ya!</h2>
            <p class="text-gray-600 mt-2">Arma tu combo de chiverías, dulces y bebidas. Paga fácil por <strong>Cuenta LAFISE</strong> o en efectivo y recibe por <strong>WhatsApp</strong>.</p>
        </div>
    </section>

    <!-- Filtros y Buscador -->
    <main class="max-w-6xl mx-auto px-4 py-8">
        <div class="flex flex-col md:flex-row justify-between items-center gap-4 mb-8">
            <!-- Botones de Categoría -->
            <div class="flex flex-wrap justify-center gap-2" id="category-filters">
                <button onclick="filterProducts('todos', this)" class="filter-btn active bg-red-600 text-white px-4 py-2 rounded-full font-semibold text-sm shadow transition">Todos</button>
                <button onclick="filterProducts('chiveria', this)" class="filter-btn bg-white text-gray-700 hover:bg-orange-100 px-4 py-2 rounded-full font-semibold text-sm shadow transition">🍿 Chiverías</button>
                <button onclick="filterProducts('golosinas', this)" class="filter-btn bg-white text-gray-700 hover:bg-orange-100 px-4 py-2 rounded-full font-semibold text-sm shadow transition">🍬 Golosinas</button>
                <button onclick="filterProducts('bebidas', this)" class="filter-btn bg-white text-gray-700 hover:bg-orange-100 px-4 py-2 rounded-full font-semibold text-sm shadow transition">🥤 Bebidas</button>
            </div>

            <!-- Buscador -->
            <div class="relative w-full md:w-72">
                <input type="text" id="search-input" onkeyup="searchProducts()" placeholder="Buscar producto..." class="w-full pl-10 pr-4 py-2 rounded-full border border-gray-300 focus:outline-none focus:ring-2 focus:ring-orange-500 bg-white shadow-sm">
                <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-3 text-gray-400"></i>
            </div>
        </div>

        <!-- Cuadrícula de Productos -->
        <div id="products-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
            <!-- Los productos se cargan dinámicamente con JS -->
        </div>
    </main>

    <!-- Panel Lateral del Carrito (Drawer) -->
    <div id="cart-overlay" onclick="toggleCart()" class="fixed inset-0 bg-black bg-opacity-50 z-50 hidden transition-opacity"></div>
    <aside id="cart-drawer" class="fixed top-0 right-0 w-full max-w-md h-full bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <!-- Cabecera Carrito -->
        <div class="p-4 bg-gray-900 text-white flex justify-between items-center">
            <h3 class="text-lg font-bold flex items-center gap-2">
                <i class="fa-solid fa-bag-shopping text-yellow-400"></i> Tu Carrito
            </h3>
            <button onclick="toggleCart()" class="text-gray-400 hover:text-white text-2xl">&times;</button>
        </div>

        <!-- Lista de Productos en Carrito -->
        <div id="cart-items" class="flex-1 p-4 overflow-y-auto cart-scroll space-y-3">
            <p class="text-center text-gray-400 mt-10">Tu carrito está vacío 🛒</p>
        </div>

        <!-- Formulario de Checkout y Pago -->
        <div class="p-4 bg-gray-50 border-t border-gray-200 space-y-3 overflow-y-auto max-h-[68vh]">
            <!-- Desglose de Subtotal, Delivery y Total -->
            <div class="bg-white p-3 rounded-xl border border-gray-200 space-y-1 text-sm">
                <div class="flex justify-between text-gray-600">
                    <span>Subtotal productos:</span>
                    <span id="cart-subtotal" class="font-semibold">C$ 0.00</span>
                </div>
                <div class="flex justify-between text-gray-600">
                    <span>Delivery (<span id="selected-zone-label">Selecciona zona</span>):</span>
                    <span id="cart-delivery" class="font-semibold text-orange-600">C$ 0.00</span>
                </div>
                <div class="flex justify-between text-base font-extrabold text-gray-900 pt-1.5 border-t border-gray-100">
                    <span>Total a Pagar:</span>
                    <span id="cart-total" class="text-red-600 text-lg">C$ 0.00</span>
                </div>
            </div>

            <!-- Datos del Cliente -->
            <div>
                <label class="block text-xs font-bold text-gray-700 uppercase">Tu Nombre *</label>
                <input type="text" id="customer-name" placeholder="Ej. Juan Pérez" class="w-full mt-1 px-3 py-2 border rounded-lg text-sm focus:ring-2 focus:ring-orange-500 outline-none">
            </div>

            <!-- Selector de Zona / Barrio -->
            <div>
                <label class="block text-xs font-bold text-gray-700 uppercase">Zona o Barrio *</label>
                <select id="customer-zone" onchange="updateCartUI()" class="w-full mt-1 px-3 py-2 border rounded-lg text-sm focus:ring-2 focus:ring-orange-500 outline-none bg-white">
                    <option value="" disabled selected>-- Elige tu zona o barrio --</option>
                    <!-- Opciones generadas desde CONFIG.deliveryZones -->
                </select>
            </div>

            <div>
                <label class="block text-xs font-bold text-gray-700 uppercase">Dirección Exacta de Entrega *</label>
                <input type="text" id="customer-address" placeholder="Ej. De la iglesia 2c al norte, casa azul" class="w-full mt-1 px-3 py-2 border rounded-lg text-sm focus:ring-2 focus:ring-orange-500 outline-none">
            </div>

            <!-- Selector de Método de Pago -->
            <div>
                <label class="block text-xs font-bold text-gray-700 uppercase mb-1">Método de Pago</label>
                <div class="grid grid-cols-2 gap-2">
                    <label class="cursor-pointer">
                        <input type="radio" name="payment-method" value="Cuenta LAFISE" checked onchange="toggleLafiseInfo()" class="peer sr-only">
                        <div class="p-2.5 text-center rounded-lg border-2 border-gray-200 peer-checked:border-emerald-700 peer-checked:bg-emerald-50 font-bold text-sm text-emerald-900 transition">
                            <i class="fa-solid fa-building-columns mr-1"></i> Cuenta LAFISE
                        </div>
                    </label>
                    <label class="cursor-pointer">
                        <input type="radio" name="payment-method" value="Efectivo" onchange="toggleLafiseInfo()" class="peer sr-only">
                        <div class="p-2.5 text-center rounded-lg border-2 border-gray-200 peer-checked:border-green-600 peer-checked:bg-green-50 font-bold text-sm text-green-800 transition">
                            <i class="fa-solid fa-money-bill-wave mr-1"></i> Efectivo
                        </div>
                    </label>
                </div>
            </div>

            <!-- Caja de Información Cuenta LAFISE -->
            <div id="lafise-info" class="bg-emerald-100 border border-emerald-300 rounded-lg p-3 text-xs text-emerald-950">
                <div class="flex items-center justify-between font-bold mb-1">
                    <span><i class="fa-solid fa-building-columns"></i> Transferencia a Cuenta LAFISE</span>
                    <button type="button" onclick="copyLafiseAccount()" class="bg-emerald-800 text-white px-2 py-0.5 rounded hover:bg-emerald-900 text-[11px]">Copiar #</button>
                </div>
                <p id="lafise-account-type" class="font-semibold text-emerald-900">Cuenta de Ahorros C$</p>
                <p>Transfiere el total (incluyendo delivery) a la cuenta LAFISE: <strong id="lafise-account" class="text-sm">0000-00000000</strong></p>
                <p class="text-[11px] text-emerald-800 mt-1">* Adjunta tu captura de comprobante en el chat de WhatsApp al enviar el pedido.</p>
            </div>

            <!-- Botón Enviar por WhatsApp -->
            <button type="button" onclick="sendWhatsAppOrder()" class="w-full bg-green-500 hover:bg-green-600 text-white font-extrabold py-3 px-4 rounded-xl shadow-lg transition flex items-center justify-center gap-2 text-base">
                <i class="fa-brands fa-whatsapp text-2xl"></i> Enviar Pedido por WhatsApp
            </button>
        </div>
    </aside>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 text-center py-6 mt-12 text-sm">
        <p>© 2026 Agencia Aguilar - Todos los derechos reservados.</p>
        <p class="text-xs mt-1">Pedidos directos por WhatsApp | Aceptamos Cuenta LAFISE y Efectivo</p>
    </footer>

    <!-- Lógica JavaScript -->
    <script>
        // ==========================================
        // CONFIGURACIÓN DE TU NEGOCIO (EDITA AQUÍ)
        // ==========================================
        const CONFIG = {
            whatsappNumber: "50586285249",          // Tu número con código de país (sin el +)
            lafiseAccount: "138035869",         // Tu número de cuenta LAFISE
            lafiseAccountType: "Cuenta de Ahorros C$", // Tipo y moneda de la cuenta
            currency: "C$",                         // Símbolo de moneda
            deliveryZones: [
                { id: "centro", name: "Zona Centro / Mercado", fee: 30 },
                { id: "norte", name: "Barrios del Norte", fee: 60 },
                { id: "sur", name: "Barrios del Sur", fee: 60 },
                { id: "retiro", name: "Retiro en Tienda (Gratis)", fee: 0 }
            ]
        };

        // ==========================================
        // CATÁLOGO DE PRODUCTOS (EDITA O AGREGA MÁS)
        // ==========================================
        const products = [
            // Chiverías
            { id: 1, name: "Tajadas de Plátano con Queso", category: "chiveria", price: 25, img: "https://images.unsplash.com/photo-1621447504864-d8686e12698c?auto=format&fit=crop&w=500&q=80", desc: "Crujientes tajadas con full polvo de queso." },
            { id: 2, name: "Papas Fritas Clásicas (Grande)", category: "chiveria", price: 45, img: "https://images.unsplash.com/photo-1566478989037-eec170784d0b?auto=format&fit=crop&w=500&q=80", desc: "Bolsa familiar de papas saladas crujientes." },
            { id: 3, name: "Nachos Picantes Fuego", category: "chiveria", price: 30, img: "https://images.unsplash.com/photo-1513456852971-30c0b8199d4d?auto=format&fit=crop&w=500&q=80", desc: "Tortillas de maíz con chile y limón intenso." },
            { id: 4, name: "Palomitas Acarameladas", category: "chiveria", price: 35, img: "https://images.unsplash.com/photo-1578849278619-e73505e9610f?auto=format&fit=crop&w=500&q=80", desc: "Dulces, crujientes y recién hechas." },
            
            // Golosinas
            { id: 5, name: "Gomitas Ácidas Surtidas", category: "golosinas", price: 20, img: "https://images.unsplash.com/photo-1582058091505-f87a2e55a40f?auto=format&fit=crop&w=500&q=80", desc: "Bolsita de 100g con azúcar ácida." },
            { id: 6, name: "Barra de Chocolate con Almendras", category: "golosinas", price: 40, img: "https://images.unsplash.com/photo-1606312619070-d48b4c652a52?auto=format&fit=crop&w=500&q=80", desc: "Chocolate con leche cremoso y almendras." },
            { id: 7, name: "Paletas Rellenas de Chicle (x3)", category: "golosinas", price: 15, img: "https://images.unsplash.com/photo-1575224300306-1b8da36134ec?auto=format&fit=crop&w=500&q=80", desc: "Sabores fresa, sandía y uva." },
            { id: 8, name: "Malvaviscos Gigantes", category: "golosinas", price: 25, img: "https://images.unsplash.com/photo-1587241321921-91a834d6d191?auto=format&fit=crop&w=500&q=80", desc: "Suaves nubes sabor vainilla y fresa." },

            // Bebidas
            { id: 9, name: "Gaseosa Cola 600ml (Bien Fría)", category: "bebidas", price: 28, img: "https://images.unsplash.com/photo-1622483767028-3f66f32aef97?auto=format&fit=crop&w=500&q=80", desc: "Botella personal helada." },
            { id: 10, name: "Jugo de Naranja Natural 500ml", category: "bebidas", price: 35, img: "https://images.unsplash.com/photo-1613478223719-2ab802602423?auto=format&fit=crop&w=500&q=80", desc: "Refrescante jugo cítrico sin conservantes." },
            { id: 11, name: "Bebida Energética 473ml", category: "bebidas", price: 55, img: "https://images.unsplash.com/photo-1622543925917-763c34d1a86e?auto=format&fit=crop&w=500&q=80", desc: "Energía instantánea bien fría." },
            { id: 12, name: "Té Helado de Durazno 500ml", category: "bebidas", price: 30, img: "https://images.unsplash.com/photo-1556679343-c7306c1976bc?auto=format&fit=crop&w=500&q=80", desc: "Sabor suave y súper refrescante." }
        ];

        let cart = [];
        let currentCategory = 'todos';

        // Inicializar página
        document.getElementById('lafise-account').innerText = CONFIG.lafiseAccount;
        document.getElementById('lafise-account-type').innerText = CONFIG.lafiseAccountType;
        populateZones();
        renderProducts(products);
        updateCartUI();

        // Llenar selector de zonas de delivery
        function populateZones() {
            const zoneSelect = document.getElementById('customer-zone');
            CONFIG.deliveryZones.forEach(zone => {
                const option = document.createElement('option');
                option.value = zone.id;
                option.textContent = `${zone.name} (+${CONFIG.currency} ${zone.fee.toFixed(2)})`;
                zoneSelect.appendChild(option);
            });
        }

        // Obtener zona seleccionada actualmente
        function getSelectedZone() {
            const zoneId = document.getElementById('customer-zone').value;
            return CONFIG.deliveryZones.find(z => z.id === zoneId) || null;
        }

        // Renderizar productos en pantalla
        function renderProducts(list) {
            const grid = document.getElementById('products-grid');
            grid.innerHTML = '';

            if (list.length === 0) {
                grid.innerHTML = `<p class="col-span-full text-center text-gray-500 py-10">No se encontraron productos.</p>`;
                return;
            }

            list.forEach(prod => {
                const badgeColor = prod.category === 'chiveria' ? 'bg-amber-500' : 
                                   prod.category === 'golosinas' ? 'bg-pink-500' : 'bg-blue-500';
                
                grid.innerHTML += `
                    <div class="bg-white rounded-2xl shadow-md overflow-hidden hover:shadow-xl transition flex flex-col justify-between border border-gray-100">
                        <div class="relative">
                            <img src="${prod.img}" alt="${prod.name}" class="w-full h-44 object-cover">
                            <span class="absolute top-2 left-2 ${badgeColor} text-white text-[10px] font-bold uppercase px-2.5 py-1 rounded-full shadow">
                                ${prod.category}
                            </span>
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between">
                            <div>
                                <h3 class="font-bold text-gray-900 text-base leading-snug">${prod.name}</h3>
                                <p class="text-xs text-gray-500 mt-1">${prod.desc}</p>
                            </div>
                            <div class="mt-4 flex items-center justify-between">
                                <span class="text-lg font-extrabold text-red-600">${CONFIG.currency} ${prod.price.toFixed(2)}</span>
                                <button onclick="addToCart(${prod.id})" class="bg-orange-500 hover:bg-orange-600 active:scale-95 text-white font-bold px-3.5 py-2 rounded-xl text-sm transition flex items-center gap-1 shadow">
                                    <i class="fa-solid fa-plus"></i> Agregar
                                </button>
                            </div>
                        </div>
                    </div>
                `;
            });
        }

        // Filtrar por categoría
        function filterProducts(category, btnEl) {
            currentCategory = category;
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.classList.remove('bg-red-600', 'text-white');
                btn.classList.add('bg-white', 'text-gray-700');
            });
            if (btnEl) {
                btnEl.classList.remove('bg-white', 'text-gray-700');
                btnEl.classList.add('bg-red-600', 'text-white');
            }

            searchProducts();
        }

        // Buscar por texto + categoría activa
        function searchProducts() {
            const query = document.getElementById('search-input').value.toLowerCase();
            const filtered = products.filter(p => {
                const matchesCat = currentCategory === 'todos' || p.category === currentCategory;
                const matchesText = p.name.toLowerCase().includes(query) || p.desc.toLowerCase().includes(query);
                return matchesCat && matchesText;
            });
            renderProducts(filtered);
        }

        // Agregar al carrito
        function addToCart(id) {
            const product = products.find(p => p.id === id);
            const existing = cart.find(item => item.id === id);

            if (existing) {
                existing.qty++;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
        }

        // Cambiar cantidad en el carrito
        function changeQty(id, delta) {
            const item = cart.find(i => i.id === id);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(i => i.id !== id);
            }
            updateCartUI();
        }

        // Actualizar interfaz del carrito, delivery y total
        function updateCartUI() {
            const cartContainer = document.getElementById('cart-items');
            const countBadge = document.getElementById('cart-count');
            const subtotalEl = document.getElementById('cart-subtotal');
            const deliveryEl = document.getElementById('cart-delivery');
            const zoneLabelEl = document.getElementById('selected-zone-label');
            const totalEl = document.getElementById('cart-total');

            const totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
            const subtotalPrice = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);
            const selectedZone = getSelectedZone();
            const deliveryFee = (cart.length > 0 && selectedZone) ? selectedZone.fee : 0;
            const totalPrice = subtotalPrice + deliveryFee;

            countBadge.innerText = totalItems;
            subtotalEl.innerText = `${CONFIG.currency} ${subtotalPrice.toFixed(2)}`;
            zoneLabelEl.innerText = selectedZone ? selectedZone.name : 'Selecciona zona';
            deliveryEl.innerText = `${CONFIG.currency} ${deliveryFee.toFixed(2)}`;
            totalEl.innerText = `${CONFIG.currency} ${totalPrice.toFixed(2)}`;

            if (cart.length === 0) {
                cartContainer.innerHTML = `<p class="text-center text-gray-400 mt-10">Tu carrito está vacío 🛒</p>`;
                return;
            }

            cartContainer.innerHTML = cart.map(item => `
                <div class="flex items-center justify-between bg-gray-50 p-3 rounded-xl border border-gray-200">
                    <div class="flex-1 pr-2">
                        <h4 class="font-bold text-sm text-gray-800">${item.name}</h4>
                        <span class="text-xs font-semibold text-red-600">${CONFIG.currency} ${(item.price * item.qty).toFixed(2)}</span>
                    </div>
                    <div class="flex items-center gap-2 bg-white border rounded-lg px-2 py-1">
                        <button onclick="changeQty(${item.id}, -1)" class="text-gray-600 hover:text-red-600 font-bold px-1">-</button>
                        <span class="text-sm font-bold w-4 text-center">${item.qty}</span>
                        <button onclick="changeQty(${item.id}, 1)" class="text-gray-600 hover:text-green-600 font-bold px-1">+</button>
                    </div>
                </div>
            `).join('');
        }

        // Abrir / Cerrar carrito
        function toggleCart() {
            const drawer = document.getElementById('cart-drawer');
            const overlay = document.getElementById('cart-overlay');
            drawer.classList.toggle('translate-x-full');
            overlay.classList.toggle('hidden');
        }

        // Mostrar/ocultar info de Cuenta LAFISE
        function toggleLafiseInfo() {
            const method = document.querySelector('input[name="payment-method"]:checked').value;
            const lafiseBox = document.getElementById('lafise-info');
            lafiseBox.style.display = method === 'Cuenta LAFISE' ? 'block' : 'none';
        }

        // Copiar número de cuenta LAFISE
        function copyLafiseAccount() {
            navigator.clipboard.writeText(CONFIG.lafiseAccount);
            alert("Número de cuenta LAFISE copiado: " + CONFIG.lafiseAccount);
        }

        // Enviar pedido a WhatsApp
        function sendWhatsAppOrder() {
            if (cart.length === 0) {
                alert("Por favor agrega al menos un producto al carrito.");
                return;
            }

            const name = document.getElementById('customer-name').value.trim();
            const zone = getSelectedZone();
            const address = document.getElementById('customer-address').value.trim();
            const payment = document.querySelector('input[name="payment-method"]:checked').value;

            if (!name || !zone || !address) {
                alert("Por favor completa tu nombre, selecciona una zona/barrio y escribe tu dirección de entrega.");
                return;
            }

            let message = `*¡HOLA! QUIERO HACER UN PEDIDO* 🍿🍬🥤\n\n`;
            message += `*Cliente:* ${name}\n`;
            message += `*Zona / Barrio:* ${zone.name}\n`;
            message += `*Dirección:* ${address}\n`;
            message += `*Método de Pago:* ${payment}\n\n`;
            message += `*Detalle del Pedido:*\n`;

            let subtotal = 0;
            cart.forEach(item => {
                const itemSubtotal = item.price * item.qty;
                subtotal += itemSubtotal;
                message += `▪ ${item.qty}x ${item.name} - ${CONFIG.currency}${itemSubtotal.toFixed(2)}\n`;
            });

            const deliveryFee = zone.fee;
            const total = subtotal + deliveryFee;

            message += `\n*Subtotal:* ${CONFIG.currency}${subtotal.toFixed(2)}\n`;
            message += `*Delivery (${zone.name}):* ${CONFIG.currency}${deliveryFee.toFixed(2)}\n`;
            message += `*TOTAL A PAGAR: ${CONFIG.currency}${total.toFixed(2)}*\n`;
            if (payment === 'Cuenta LAFISE') {
                message += `_(Adjunto mi comprobante de transferencia a Cuenta LAFISE)_ 🏦`;
            }

            const url = `https://wa.me/${CONFIG.whatsappNumber}?text=${encodeURIComponent(message)}`;
            window.open(url, '_blank');
        }
    </script>
</body>
</html>
