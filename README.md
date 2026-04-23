<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Placer Privado | Tienda + Admin</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Inter', sans-serif; }
        body { background: #0e0c12; color: #e9dfef; }
        .top-bar { background: #2c1e33; color: #e2c7f0; text-align: center; padding: 0.6rem; font-size: 0.8rem; }
        .main-header { background: #14111a; padding: 1rem 2rem; display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; border-bottom: 1px solid #2a2435; position: sticky; top: 0; z-index: 100; }
        .logo h1 { font-size: 1.7rem; background: linear-gradient(135deg, #e0b3ff, #b77be0); background-clip: text; -webkit-background-clip: text; color: transparent; }
        .logo span { font-size: 0.7rem; color: #a198b0; display: block; }
        .search-bar { display: flex; background: #201c2a; border-radius: 40px; padding: 0.3rem 0.8rem; border: 1px solid #3a2e48; }
        .search-bar input { background: transparent; border: none; padding: 0.5rem; width: 200px; outline: none; color: white; }
        .search-bar button { background: none; border: none; color: #cbb2e6; cursor: pointer; }
        .cart-icon { position: relative; cursor: pointer; font-size: 1.6rem; color: #e0b3ff; }
        .cart-count { position: absolute; top: -8px; right: -12px; background: #b847e0; color: white; font-size: 0.7rem; border-radius: 50%; width: 20px; height: 20px; display: flex; align-items: center; justify-content: center; }
        .admin-btn { background: #2c1e33; border: none; color: white; padding: 0.4rem 1rem; border-radius: 30px; cursor: pointer; font-size: 0.8rem; }
        .categories { background: #100e17; padding: 0.8rem 2rem; display: flex; gap: 0.8rem; flex-wrap: wrap; border-bottom: 1px solid #26212f; position: sticky; top: 74px; z-index: 99; }
        .cat-btn { background: #201c2a; border: none; padding: 0.5rem 1.2rem; border-radius: 30px; cursor: pointer; color: #cfc5e0; }
        .cat-btn.active, .cat-btn:hover { background: #b847e0; color: white; }
        .products-container { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 2rem; padding: 2rem; max-width: 1400px; margin: 0 auto; }
        .product-card { background: #14111a; border-radius: 24px; overflow: hidden; border: 1px solid #2a2435; transition: transform 0.2s; }
        .product-card:hover { transform: translateY(-5px); border-color: #b847e0; }
        .product-img { background: #1e1929; height: 220px; display: flex; align-items: center; justify-content: center; overflow: hidden; }
        .product-img img { width: 100%; height: 100%; object-fit: cover; }
        .product-img .emoji-placeholder { font-size: 3.5rem; }
        .product-info { padding: 1rem; }
        .product-title { font-weight: 700; }
        .product-category { font-size: 0.7rem; text-transform: uppercase; color: #aa99c2; margin: 0.3rem 0; }
        .price { font-weight: 700; font-size: 1.3rem; color: #e0b3ff; }
        .stock { font-size: 0.75rem; color: #a3e0c0; background: #1f2a25; display: inline-block; padding: 0.2rem 0.6rem; border-radius: 20px; margin: 0.5rem 0; }
        .btn-add { background: #b847e0; color: white; border: none; padding: 0.6rem; border-radius: 40px; font-weight: bold; cursor: pointer; width: 100%; margin-top: 0.5rem; }
        .btn-add.disabled { background: #3a2e48; cursor: not-allowed; opacity: 0.6; }
        .admin-controls { display: flex; gap: 0.5rem; margin-top: 0.5rem; }
        .admin-controls button { background: #26212f; border: none; color: #e0b3ff; padding: 0.3rem; border-radius: 20px; cursor: pointer; font-size: 0.7rem; flex: 1; }
        .admin-controls button:hover { background: #b847e0; color: white; }
        /* Modal admin */
        .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); z-index: 300; align-items: center; justify-content: center; }
        .modal.active { display: flex; }
        .modal-content { background: #14111a; border-radius: 24px; padding: 2rem; width: 90%; max-width: 500px; border: 1px solid #b847e0; }
        .modal-content h2 { color: #e0b3ff; margin-bottom: 1rem; }
        .modal-content input, .modal-content select { width: 100%; padding: 0.7rem; margin-bottom: 1rem; background: #201c2a; border: 1px solid #3a2e48; border-radius: 12px; color: white; }
        .modal-content button { background: #b847e0; color: white; border: none; padding: 0.7rem; border-radius: 40px; cursor: pointer; width: 100%; }
        .modal-close { background: #3a2e48; margin-top: 0.5rem; }
        /* Cart drawer */
        .cart-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7); z-index: 200; visibility: hidden; opacity: 0; transition: 0.3s; }
        .cart-overlay.open { visibility: visible; opacity: 1; }
        .cart-drawer { position: fixed; right: 0; top: 0; width: 380px; max-width: 90vw; height: 100%; background: #14111a; border-left: 1px solid #2a2435; display: flex; flex-direction: column; transform: translateX(100%); transition: transform 0.3s; }
        .cart-overlay.open .cart-drawer { transform: translateX(0); }
        .cart-header { padding: 1rem; border-bottom: 1px solid #2a2435; display: flex; justify-content: space-between; }
        .cart-items { flex: 1; overflow-y: auto; padding: 1rem; }
        .cart-item { display: flex; gap: 10px; margin-bottom: 1rem; border-bottom: 1px solid #26212f; padding-bottom: 0.5rem; }
        .cart-item-img { width: 50px; height: 50px; background: #1e1929; border-radius: 10px; display: flex; align-items: center; justify-content: center; overflow: hidden; }
        .cart-footer { padding: 1rem; border-top: 1px solid #2a2435; }
        .total-row { display: flex; justify-content: space-between; font-weight: bold; font-size: 1.2rem; }
        .checkout-btn { background: #b847e0; color: white; border: none; width: 100%; padding: 0.8rem; border-radius: 40px; font-weight: bold; cursor: pointer; margin-top: 1rem; }
        .payment-methods { display: flex; justify-content: center; gap: 14px; margin-top: 1rem; font-size: 1.3rem; }
        .close-cart { background: none; border: none; font-size: 1.5rem; cursor: pointer; color: white; }
        .empty-cart { text-align: center; padding: 2rem; color: #8e7aac; }
        footer { text-align: center; padding: 2rem; color: #7c6e8c; border-top: 1px solid #26212f; font-size: 0.8rem; }
        @media (max-width: 700px) { .main-header { flex-direction: column; gap: 10px; } .categories { top: 118px; overflow-x: auto; } }
    </style>
</head>
<body>
<div class="top-bar">🔒 Envío discreto | Admin: agregá productos desde /admin</div>
<div class="main-header">
    <div class="logo"><h1>Placer Privado</h1><span>Bienestar íntimo</span></div>
    <div class="search-bar"><input type="text" id="searchInput" placeholder="Buscar..."><button id="searchBtn"><i class="fas fa-search"></i></button></div>
    <div style="display: flex; gap: 1rem; align-items: center;">
        <button class="admin-btn" id="openAdminBtn"><i class="fas fa-lock"></i> Admin</button>
        <div class="cart-icon" id="cartIcon"><i class="fas fa-shopping-bag"></i><span class="cart-count" id="cartCount">0</span></div>
    </div>
</div>
<div class="categories" id="categoriesContainer"></div>
<div class="products-container" id="productsContainer"></div>

<!-- Modal Admin (para agregar/editar) -->
<div id="adminModal" class="modal">
    <div class="modal-content">
        <h2 id="modalTitle">Agregar Producto</h2>
        <input type="text" id="prodNombre" placeholder="Nombre">
        <select id="prodCategoria">
            <option value="vibradores">Vibradores</option><option value="lubricantes">Lubricantes</option>
            <option value="lenceria">Lencería</option><option value="accesorios">Accesorios</option>
            <option value="juguetes">Juguetes</option>
            <option value="preservativos">Preservativos</option><option value="juegos eroticos">Juegos Eróticos</option>
            <option value="masajeadores">Masajeadores</option><option value="disfraces">Disfraces</option>
        </select>
        <input type="number" id="prodPrecio" placeholder="Precio" step="1">
        <input type="number" id="prodStock" placeholder="Stock">
        <input type="file" id="prodImagen" accept="image/jpeg,image/png,image/jpg">
        <button id="saveProductBtn">Guardar</button>
        <button class="modal-close" id="closeModalBtn">Cancelar</button>
    </div>
</div>

<!-- Modal login admin -->
<div id="loginModal" class="modal">
    <div class="modal-content">
        <h2>Acceso Administrador</h2>
        <input type="password" id="adminPassword" placeholder="Contraseña">
        <button id="loginBtn">Ingresar</button>
        <button class="modal-close" id="closeLoginBtn">Cancelar</button>
    </div>
</div>

<!-- Carrito drawer -->
<div id="cartOverlay" class="cart-overlay"><div class="cart-drawer"><div class="cart-header"><span><i class="fas fa-heart"></i> Mi Carrito</span><button class="close-cart" id="closeCartBtn">&times;</button></div><div class="cart-items" id="cartItemsList"></div><div class="cart-footer"><div class="total-row"><span>Total:</span><span id="cartTotal">$0</span></div><button class="checkout-btn" id="checkoutBtn">Pagar</button><div class="payment-methods"><i class="fab fa-cc-visa"></i><i class="fab fa-cc-mastercard"></i><i class="fab fa-paypal"></i></div></div></div></div>
<footer>🛡️ Placer Privado – Panel admin: /admin (contraseña: admin123)</footer>

<script>
    // ========== PRODUCTOS BASE ==========
    const productosBase = [
        { id: 1, nombre: "Vibrador Clásico", categoria: "vibradores", precio: 12500, stock: 15, imagenTipo: "emoji", imagenUrl: "🌀" },
        { id: 2, nombre: "Lubricante Íntimo", categoria: "lubricantes", precio: 4800, stock: 30, imagenTipo: "emoji", imagenUrl: "💧" },
        { id: 3, nombre: "Preservativos Extra Sensitive", categoria: "preservativos", precio: 3200, stock: 50, imagenTipo: "emoji", imagenUrl: "🔵" },
        { id: 4, nombre: "Juego de Dados Eróticos", categoria: "juegos eroticos", precio: 8900, stock: 12, imagenTipo: "emoji", imagenUrl: "🎲" },
        { id: 5, nombre: "Masajeador Corporal", categoria: "masajeadores", precio: 15900, stock: 8, imagenTipo: "emoji", imagenUrl: "🪶" },
        { id: 6, nombre: "Disfraz Enfermera", categoria: "disfraces", precio: 24900, stock: 5, imagenTipo: "emoji", imagenUrl: "👩‍⚕️" },
        { id: 7, nombre: "Anillo Vibrador", categoria: "vibradores", precio: 6900, stock: 8, imagenTipo: "emoji", imagenUrl: "⭕" },
        { id: 8, nombre: "Lencería Encaje", categoria: "lenceria", precio: 13400, stock: 6, imagenTipo: "emoji", imagenUrl: "🖤" },
        { id: 9, nombre: "Bolas Chinas", categoria: "juguetes", precio: 10900, stock: 9, imagenTipo: "emoji", imagenUrl: "⚪" },
        { id: 10, nombre: "Disfraz Policial", categoria: "disfraces", precio: 22900, stock: 4, imagenTipo: "emoji", imagenUrl: "👮" }
    ];

    let productos = [];
    let carrito = [];
    let activeCategory = "todos";
    let searchTerm = "";
    let nextId = 100;
    let editingId = null;

    // Cargar productos guardados
    function cargarProductos() {
        const guardado = localStorage.getItem("sexshop_productos");
        if (guardado) {
            productos = JSON.parse(guardado);
            const maxId = Math.max(...productos.map(p => p.id), 0);
            nextId = maxId + 1;
        } else {
            productos = JSON.parse(JSON.stringify(productosBase));
            nextId = 101;
            guardarProductos();
        }
    }

    function guardarProductos() {
        localStorage.setItem("sexshop_productos", JSON.stringify(productos));
    }

    function guardarImagenes() {
        const map = {};
        productos.forEach(p => {
            if (p.imagenTipo === "url") map[p.id] = p.imagenUrl;
        });
        localStorage.setItem("sexshop_imagenes_admin", JSON.stringify(map));
    }

    function actualizarImagenProducto(id, dataURL) {
        const producto = productos.find(p => p.id === id);
        if (producto) {
            producto.imagenTipo = "url";
            producto.imagenUrl = dataURL;
            guardarProductos();
            guardarImagenes();
            renderizarProductos();
            renderizarCarrito();
        }
    }

    function agregarProducto(nombre, categoria, precio, stock, imagenDataURL = null) {
        const nuevoId = nextId++;
        const nuevoProducto = {
            id: nuevoId, nombre, categoria, precio: parseInt(precio), stock: parseInt(stock),
            imagenTipo: imagenDataURL ? "url" : "emoji",
            imagenUrl: imagenDataURL || "📦"
        };
        productos.push(nuevoProducto);
        guardarProductos();
        if (imagenDataURL) guardarImagenes();
        renderizarCategorias();
        renderizarProductos();
    }

    function editarProducto(id, nombre, categoria, precio, stock, imagenDataURL = null) {
        const index = productos.findIndex(p => p.id === id);
        if (index !== -1) {
            productos[index].nombre = nombre;
            productos[index].categoria = categoria;
            productos[index].precio = parseInt(precio);
            productos[index].stock = parseInt(stock);
            if (imagenDataURL) {
                productos[index].imagenTipo = "url";
                productos[index].imagenUrl = imagenDataURL;
            }
            guardarProductos();
            if (imagenDataURL) guardarImagenes();
            renderizarCategorias();
            renderizarProductos();
        }
    }

    function eliminarProducto(id) {
        productos = productos.filter(p => p.id !== id);
        guardarProductos();
        renderizarCategorias();
        renderizarProductos();
        renderizarCarrito();
    }

    function renderizarImagen(producto) {
        if (producto.imagenTipo === "url" && producto.imagenUrl) {
            return `<img src="${producto.imagenUrl}" alt="${producto.nombre}">`;
        }
        return `<div class="emoji-placeholder">${producto.imagenUrl || "📦"}</div>`;
    }

    // ========== CARRITO ==========
    function actualizarContadorCarrito() {
        const total = carrito.reduce((acc, i) => acc + i.cantidad, 0);
        document.getElementById("cartCount").innerText = total;
    }
    function guardarCarrito() { localStorage.setItem("sexshopCarrito", JSON.stringify(carrito)); }
    function cargarCarrito() {
        const stored = localStorage.getItem("sexshopCarrito");
        if (stored) { carrito = JSON.parse(stored); actualizarContadorCarrito(); renderizarCarrito(); }
    }
    function agregarAlCarrito(productoId) {
        const producto = productos.find(p => p.id === productoId);
        if (!producto) return;
        const item = carrito.find(i => i.id === productoId);
        const cantActual = item ? item.cantidad : 0;
        if (cantActual >= producto.stock) { alert("Stock insuficiente"); return; }
        if (item) item.cantidad++;
        else carrito.push({ id: producto.id, cantidad: 1, producto: producto });
        actualizarContadorCarrito(); guardarCarrito(); renderizarCarrito(); renderizarProductos();
    }
    function cambiarCantidad(id, delta) {
        const index = carrito.findIndex(i => i.id === id);
        if (index === -1) return;
        const item = carrito[index];
        const prod = productos.find(p => p.id === id);
        const nueva = item.cantidad + delta;
        if (nueva <= 0) carrito.splice(index, 1);
        else if (nueva > prod.stock) { alert("Stock máximo"); return; }
        else item.cantidad = nueva;
        actualizarContadorCarrito(); guardarCarrito(); renderizarCarrito(); renderizarProductos();
    }
    function eliminarItemCarrito(id) {
        carrito = carrito.filter(i => i.id !== id);
        actualizarContadorCarrito(); guardarCarrito(); renderizarCarrito(); renderizarProductos();
    }
    function renderizarCarrito() {
        const container = document.getElementById("cartItemsList");
        const totalSpan = document.getElementById("cartTotal");
        if (!container) return;
        if (carrito.length === 0) { container.innerHTML = `<div class="empty-cart">Carrito vacío</div>`; totalSpan.innerText = "$0"; return; }
        let total = 0, html = "";
        for (let item of carrito) {
            const p = item.producto;
            const subtotal = p.precio * item.cantidad;
            total += subtotal;
            let imgHtml = (p.imagenTipo === "url" && p.imagenUrl) ? `<img src="${p.imagenUrl}" style="width:100%;height:100%;object-fit:cover;">` : `<div style="font-size:1.5rem;">${p.imagenUrl || "📦"}</div>`;
            html += `<div class="cart-item"><div class="cart-item-img">${imgHtml}</div><div><div>${p.nombre}</div><div>$${p.precio.toLocaleString()}</div><div><button class="cart-qty-btn" data-id="${p.id}" data-delta="-1">-</button> ${item.cantidad} <button class="cart-qty-btn" data-id="${p.id}" data-delta="1">+</button> <button class="remove-item" data-id="${p.id}"><i class="fas fa-trash"></i></button></div></div><div>$${subtotal.toLocaleString()}</div></div>`;
        }
        container.innerHTML = html;
        totalSpan.innerText = `$${total.toLocaleString()}`;
        document.querySelectorAll('.cart-qty-btn').forEach(btn => btn.addEventListener('click', () => cambiarCantidad(parseInt(btn.dataset.id), parseInt(btn.dataset.delta))));
        document.querySelectorAll('.remove-item').forEach(btn => btn.addEventListener('click', () => eliminarItemCarrito(parseInt(btn.dataset.id))));
    }

    // ========== UI PRODUCTOS ==========
    function obtenerFiltrados() {
        let filtrados = productos.filter(p => activeCategory === "todos" || p.categoria === activeCategory);
        if (searchTerm.trim()) {
            const term = searchTerm.toLowerCase();
            filtrados = filtrados.filter(p => p.nombre.toLowerCase().includes(term));
        }
        return filtrados;
    }

    function renderizarProductos() {
        const container = document.getElementById("productsContainer");
        if (!container) return;
        const filtrados = obtenerFiltrados();
        if (filtrados.length === 0) { container.innerHTML = `<div style="grid-column:1/-1;text-align:center;padding:3rem;">No hay productos</div>`; return; }
        let html = "";
        const isAdmin = sessionStorage.getItem("admin_logged") === "true";
        filtrados.forEach(prod => {
            const enCarro = carrito.find(i => i.id === prod.id);
            const stockRestante = prod.stock - (enCarro?.cantidad || 0);
            html += `<div class="product-card"><div class="product-img">${renderizarImagen(prod)}</div><div class="product-info"><div class="product-title">${prod.nombre}</div><div class="product-category">${prod.categoria}</div><div class="price">$${prod.precio.toLocaleString()}</div><div class="stock">Stock: ${stockRestante}</div><button class="btn-add ${stockRestante <= 0 ? 'disabled' : ''}" data-id="${prod.id}" ${stockRestante <= 0 ? 'disabled' : ''}><i class="fas fa-heart"></i> Agregar</button>`;
            if (isAdmin) {
                html += `<div class="admin-controls"><button class="edit-product" data-id="${prod.id}"><i class="fas fa-edit"></i> Editar</button><button class="delete-product" data-id="${prod.id}"><i class="fas fa-trash"></i> Eliminar</button><button class="upload-img-admin" data-id="${prod.id}"><i class="fas fa-image"></i> Cambiar imagen</button></div>`;
            }
            html += `</div></div>`;
        });
        container.innerHTML = html;
        document.querySelectorAll('.btn-add:not(.disabled)').forEach(btn => btn.addEventListener('click', () => agregarAlCarrito(parseInt(btn.dataset.id))));
        if (isAdmin) {
            document.querySelectorAll('.edit-product').forEach(btn => btn.addEventListener('click', () => abrirEditor(parseInt(btn.dataset.id))));
            document.querySelectorAll('.delete-product').forEach(btn => btn.addEventListener('click', () => { if (confirm("¿Eliminar producto?")) eliminarProducto(parseInt(btn.dataset.id)); }));
            document.querySelectorAll('.upload-img-admin').forEach(btn => btn.addEventListener('click', () => { const id = parseInt(btn.dataset.id); const input = document.createElement('input'); input.type = 'file'; input.accept = 'image/*'; input.onchange = e => { const file = e.target.files[0]; if (file) { const reader = new FileReader(); reader.onload = ev => actualizarImagenProducto(id, ev.target.result); reader.readAsDataURL(file); } }; input.click(); }));
        }
    }

    function renderizarCategorias() {
        const cats = ["todos", ...new Set(productos.map(p => p.categoria))];
        const container = document.getElementById("categoriesContainer");
        container.innerHTML = "";
        cats.forEach(cat => {
            const btn = document.createElement("button");
            btn.classList.add("cat-btn");
            if (activeCategory === cat) btn.classList.add("active");
            btn.innerText = cat === "todos" ? "Todos" : cat;
            btn.onclick = () => { activeCategory = cat; searchTerm = document.getElementById("searchInput").value; renderizarCategorias(); renderizarProductos(); };
            container.appendChild(btn);
        });
    }

    // ========== ADMIN ==========
    function abrirEditor(id = null) {
        editingId = id;
        const modal = document.getElementById("adminModal");
        const title = document.getElementById("modalTitle");
        if (id) {
            const prod = productos.find(p => p.id === id);
            if (!prod) return;
            title.innerText = "Editar Producto";
            document.getElementById("prodNombre").value = prod.nombre;
            document.getElementById("prodCategoria").value = prod.categoria;
            document.getElementById("prodPrecio").value = prod.precio;
            document.getElementById("prodStock").value = prod.stock;
        } else {
            title.innerText = "Agregar Producto";
            document.getElementById("prodNombre").value = "";
            document.getElementById("prodCategoria").value = "vibradores";
            document.getElementById("prodPrecio").value = "";
            document.getElementById("prodStock").value = "";
        }
        document.getElementById("prodImagen").value = "";
        modal.classList.add("active");
    }

    function guardarDesdeModal() {
        const nombre = document.getElementById("prodNombre").value.trim();
        const categoria = document.getElementById("prodCategoria").value;
        const precio = parseInt(document.getElementById("prodPrecio").value);
        const stock = parseInt(document.getElementById("prodStock").value);
        const fileInput = document.getElementById("prodImagen");
        if (!nombre || isNaN(precio) || isNaN(stock)) { alert("Completá todos los campos"); return; }
        const procesarImagen = (dataURL) => {
            if (editingId) editarProducto(editingId, nombre, categoria, precio, stock, dataURL);
            else agregarProducto(nombre, categoria, precio, stock, dataURL);
            document.getElementById("adminModal").classList.remove("active");
            editingId = null;
        };
        if (fileInput.files.length > 0) {
            const reader = new FileReader();
            reader.onload = e => procesarImagen(e.target.result);
            reader.readAsDataURL(fileInput.files[0]);
        } else {
            procesarImagen(null);
        }
    }

    // ========== LOGIN ==========
    function mostrarLogin() { document.getElementById("loginModal").classList.add("active"); }
    function login(psw) {
        if (psw === "admin123") {
            sessionStorage.setItem("admin_logged", "true");
            document.getElementById("loginModal").classList.remove("active");
            renderizarProductos();
            alert("Modo administrador activado. Ahora podés editar/eliminar productos.");
        } else { alert("Contraseña incorrecta"); }
    }
    function logout() { sessionStorage.removeItem("admin_logged"); renderizarProductos(); alert("Sesión admin cerrada"); }

    // ========== INICIALIZACIÓN ==========
    function toggleCart(open) {
        if (open) { document.getElementById("cartOverlay").classList.add("open"); renderizarCarrito(); }
        else document.getElementById("cartOverlay").classList.remove("open");
    }
    function simularPago() {
        if (carrito.length === 0) { alert("Carrito vacío"); return; }
        const total = carrito.reduce((s, i) => s + (i.producto.precio * i.cantidad), 0);
        if (confirm(`Total: $${total.toLocaleString()}\n¿Confirmar compra?`)) {
            alert("✅ Compra realizada. Envío discreto.");
            carrito = []; actualizarContadorCarrito(); guardarCarrito(); renderizarCarrito(); renderizarProductos(); toggleCart(false);
        }
    }

    document.addEventListener("DOMContentLoaded", () => {
        cargarProductos();
        cargarCarrito();
        renderizarCategorias();
        renderizarProductos();
        document.getElementById("searchBtn").onclick = () => { searchTerm = document.getElementById("searchInput").value; activeCategory = "todos"; renderizarCategorias(); renderizarProductos(); };
        document.getElementById("cartIcon").onclick = () => toggleCart(true);
        document.getElementById("closeCartBtn").onclick = () => toggleCart(false);
        document.getElementById("cartOverlay").onclick = (e) => { if (e.target === document.getElementById("cartOverlay")) toggleCart(false); };
        document.getElementById("checkoutBtn").onclick = simularPago;
        document.getElementById("openAdminBtn").onclick = () => { if (sessionStorage.getItem("admin_logged") === "true") { if (confirm("Ya estás en modo admin. ¿Cerrar sesión?")) logout(); else abrirEditor(); } else mostrarLogin(); };
        document.getElementById("loginBtn").onclick = () => login(document.getElementById("adminPassword").value);
        document.getElementById("closeLoginBtn").onclick = () => document.getElementById("loginModal").classList.remove("active");
        document.getElementById("saveProductBtn").onclick = guardarDesdeModal;
        document.getElementById("closeModalBtn").onclick = () => { document.getElementById("adminModal").classList.remove("active"); editingId = null; };
        document.getElementById("adminPassword").addEventListener("keypress", (e) => { if (e.key === "Enter") login(e.target.value); });
    });
</script>
</body>
</html>
