# shop-acc-LQ.com
<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Shop Demo - Website bán hàng (mẫu)</title>
  <style>
    :root{--accent:#2563eb;--bg:#f7f7fb;--card:#ffffff}
    *{box-sizing:border-box}
    body{font-family:Inter,system-ui,Segoe UI,Roboto,Helvetica,Arial; margin:0; background:var(--bg); color:#0f172a}
    header{background:linear-gradient(90deg,#ffffffcc, #f0f9ff); padding:18px 20px; display:flex; gap:12px; align-items:center; justify-content:space-between; border-bottom:1px solid #e6eef8}
    .brand{display:flex; gap:12px; align-items:center}
    .logo{width:44px;height:44px;border-radius:10px;background:var(--accent);display:grid;place-items:center;color:#fff;font-weight:700}
    .search{flex:1; margin:0 18px}
    .search input{width:100%;padding:10px 12px;border-radius:8px;border:1px solid #dbeafe}
    main{padding:20px;max-width:1160px;margin:0 auto}
    .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:18px}
    .card{background:var(--card);border-radius:12px;padding:12px;border:1px solid #eef2ff;box-shadow:0 6px 18px rgba(16,24,40,0.04)}
    .thumb{width:100%;height:160px;background:#eef2ff;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:14px;color:#64748b}
    .title{font-weight:600;margin-top:10px}
    .price{color:var(--accent);font-weight:700;margin-top:6px}
    .btn{display:inline-block;padding:8px 12px;border-radius:8px;border:none;background:var(--accent);color:#fff;cursor:pointer}
    .btn.secondary{background:#e6eef8;color:var(--accent);border:1px solid #e0f2ff}
    .cart-btn{position:relative}
    .badge{position:absolute;right:-8px;top:-8px;background:#ef4444;color:white;border-radius:999px;padding:4px 7px;font-size:12px}
    .topbar{display:flex;gap:8px;align-items:center}
    footer{padding:20px;text-align:center;color:#64748b}
    .controls{display:flex;gap:8px;flex-wrap:wrap}
    .admin-panel{position:fixed;right:18px;bottom:18px;background:linear-gradient(180deg,#fff,#f8fafc);padding:12px;border-radius:12px;border:1px solid #e6eef8;box-shadow:0 10px 30px rgba(2,6,23,0.06)}
    .modal{position:fixed;left:0;top:0;right:0;bottom:0;background:rgba(2,6,23,0.45);display:grid;place-items:center}
    .modal .box{width:90%;max-width:560px;background:white;padding:18px;border-radius:12px}
    @media (max-width:640px){.thumb{height:120px}}
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo">S</div>
      <div>
        <div style="font-weight:700">Shop Demo</div>
        <div style="font-size:12px;color:#6b7280">Mẫu website bán hàng (không dùng cho giao dịch tài khoản game)</div>
      </div>
    </div>

    <div class="search">
      <input id="q" placeholder="Tìm sản phẩm, ví dụ: thẻ, skin, dịch vụ..." />
    </div>

    <div class="topbar">
      <button class="btn secondary" id="clearStorage">Reset dữ liệu</button>
      <button class="btn" id="toggleAdmin">Admin</button>
      <button class="btn cart-btn" id="openCart">Giỏ hàng <span id="cartCount" class="badge" style="display:none">0</span></button>
    </div>
  </header>

  <main>
    <section style="display:flex;justify-content:space-between;align-items:center;margin-bottom:16px">
      <h1 style="margin:0">Sản phẩm</h1>
      <div class="controls">
        <select id="sort"><option value="default">Sắp xếp</option><option value="price-asc">Giá tăng</option><option value="price-desc">Giá giảm</option></select>
      </div>
    </section>

    <div id="products" class="grid"></div>

    <div style="margin-top:28px;display:flex;gap:12px;flex-wrap:wrap">
      <div class="card" style="flex:1;min-width:260px">
        <h3>Giới thiệu</h3>
        <p style="margin:6px 0;color:#475569">Đây là website mẫu để học tập và thử nghiệm. Không khuyến khích dùng để mua/bán tài khoản game — đó có thể vi phạm điều khoản dịch vụ.</p>
      </div>
      <div class="card" style="width:260px">
        <h3>Hướng dẫn nhanh</h3>
        <ol style="margin:6px 0 0 18px;color:#475569;font-size:14px">
          <li>Nhấn <b>Admin</b> để thêm/sửa sản phẩm (lưu trữ cục bộ).</li>
          <li>Thêm sản phẩm, bấm <b>Thêm vào giỏ</b>.</li>
          <li>Checkout là mô phỏng — tích hợp thanh toán cần backend.
        </ol>
      </div>
    </div>
  </main>

  <footer>
    © Demo • Tạo bởi bạn — Host trên Github Pages / Netlify / Vercel
  </footer>

  <!-- Admin floating panel -->
  <div class="admin-panel" id="adminPanel" style="display:none">
    <strong>Admin (lưu cục bộ)</strong>
    <div style="margin-top:8px;display:flex;flex-direction:column;gap:8px">
      <input id="pTitle" placeholder="Tên sản phẩm" />
      <input id="pPrice" placeholder="Giá (VNĐ)" />
      <input id="pImage" placeholder="URL ảnh (bỏ trống dùng placeholder)" />
      <button class="btn" id="addProduct">Thêm/Sửa sản phẩm</button>
    </div>
  </div>

  <!-- Cart modal -->
  <div class="modal" id="cartModal" style="display:none">
    <div class="box">
      <h3>Giỏ hàng</h3>
      <div id="cartList" style="margin-top:12px"></div>
      <div style="margin-top:12px;display:flex;gap:8px;justify-content:flex-end">
        <button class="btn secondary" id="closeCart">Đóng</button>
        <button class="btn" id="checkout">Thanh toán (mô phỏng)</button>
      </div>
    </div>
  </div>

  <script>
    // Demo store - dữ liệu lưu ở localStorage
    const DEFAULT_PRODUCTS = [
      {id:'p1',title:'Thẻ nạp - 100K',price:100000,image:''},
      {id:'p2',title:'Gói vật phẩm x5',price:50000,image:''},
      {id:'p3',title:'Dịch vụ cày thuê (demo)',price:200000,image:''}
    ];

    function $(id){return document.getElementById(id)}

    // load products
    let products = JSON.parse(localStorage.getItem('products_v1')||'null');
    if(!products){ products = DEFAULT_PRODUCTS; localStorage.setItem('products_v1', JSON.stringify(products)); }

    let cart = JSON.parse(localStorage.getItem('cart_v1')||'[]');

    function renderProducts(list){
      const wrap = $('products'); wrap.innerHTML='';
      if(list.length===0){ wrap.innerHTML='<div style="grid-column:1/-1;padding:20px;background:#fff;border-radius:12px">Không có sản phẩm</div>'; return }
      list.forEach(p=>{
        const div = document.createElement('div'); div.className='card';
        div.innerHTML = `
          <div class="thumb">${p.image?'<img src="'+p.image+'" alt="'+p.title+'" style="max-width:100%;max-height:100%;border-radius:6px">':'<div style="text-align:center">Ảnh</div>'}</div>
          <div class="title">${p.title}</div>
          <div class="price">${formatCurrency(p.price)}</div>
          <div style="margin-top:10px;display:flex;gap:8px">
            <button class="btn" data-id="${p.id}">Thêm vào giỏ</button>
            <button class="btn secondary" data-edit="${p.id}">Sửa</button>
          </div>
        `;
        wrap.appendChild(div);
      });
      // add handlers
      wrap.querySelectorAll('.btn').forEach(b=>{
        if(b.dataset.id) b.onclick = ()=>{ addToCart(b.dataset.id) }
        if(b.dataset.edit) b.onclick = ()=>{ startEdit(b.dataset.edit) }
      })
    }

    function formatCurrency(n){ return n.toString().replace(/\B(?=(\d{3})+(?!\d))/g,',') + ' ₫' }

    function addToCart(id){
      const prod = products.find(p=>p.id===id); if(!prod) return;
      const item = cart.find(c=>c.id===id);
      if(item) item.q++; else cart.push({id:id,title:prod.title,price:prod.price,q:1});
      saveCart(); updateCartUI();
      alert('Đã thêm vào giỏ: '+prod.title);
    }

    function saveCart(){ localStorage.setItem('cart_v1', JSON.stringify(cart)); }
    function updateCartUI(){
      const count = cart.reduce((s,i)=>s+i.q,0);
      const el = $('cartCount'); if(count>0){ el.style.display='inline-block'; el.textContent=count } else el.style.display='none';
    }

    function openCart(){
      $('cartModal').style.display='grid'; renderCartList();
    }
    function closeCart(){ $('cartModal').style.display='none'; }

    function renderCartList(){
      const list = $('cartList'); list.innerHTML='';
      if(cart.length===0){ list.innerHTML='<div>Giỏ hàng trống</div>'; return }
      cart.forEach(it=>{
        const row = document.createElement('div'); row.style.display='flex'; row.style.justifyContent='space-between'; row.style.alignItems='center'; row.style.padding='8px 0';
        row.innerHTML = `<div><b>${it.title}</b><div style="font-size:13px;color:#64748b">${formatCurrency(it.price)} × ${it.q}</div></div><div><button class='btn small' data-minus='${it.id}'>-</button> <button class='btn small' data-plus='${it.id}'>+</button> <button class='btn secondary' data-rm='${it.id}'>Xóa</button></div>`;
        list.appendChild(row);
      });
      list.querySelectorAll('[data-plus]').forEach(b=>b.onclick=()=>{ changeQty(b.dataset.plus,1) });
      list.querySelectorAll('[data-minus]').forEach(b=>b.onclick=()=>{ changeQty(b.dataset.minus,-1) });
      list.querySelectorAll('[data-rm]').forEach(b=>b.onclick=()=>{ removeItem(b.dataset.rm) });
      const total = cart.reduce((s,i)=>s+i.price*i.q,0);
      const foot = document.createElement('div'); foot.style.marginTop='12px'; foot.style.textAlign='right'; foot.innerHTML = '<div style="font-weight:700">Tổng: '+formatCurrency(total)+'</div>';
      list.appendChild(foot);
    }

    function changeQty(id,delta){ const it = cart.find(c=>c.id===id); if(!it) return; it.q += delta; if(it.q<=0) cart = cart.filter(c=>c.id!==id); saveCart(); renderCartList(); updateCartUI(); }
    function removeItem(id){ cart = cart.filter(c=>c.id!==id); saveCart(); renderCartList(); updateCartUI(); }

    function checkout(){
      if(cart.length===0){ alert('Giỏ hàng trống'); return }
      // demo: clear cart and show receipt
      const total = cart.reduce((s,i)=>s+i.price*i.q,0);
      alert('Thanh toán mô phỏng — tổng: '+formatCurrency(total)+'\nCảm ơn bạn!');
      cart = []; saveCart(); renderCartList(); updateCartUI(); closeCart();
    }

    // admin
    function toggleAdmin(){ const p = $('adminPanel'); p.style.display = p.style.display==='none'? 'block':'none' }
    function addOrEditProduct(){
      const t = $('pTitle').value.trim(); const pr = Number($('pPrice').value||0); const img = $('pImage').value.trim();
      if(!t || !pr){ alert('Nhập tên và giá'); return }
      // new id
      const id = 'p'+(Date.now().toString(36))
      products.unshift({id:id,title:t,price:pr,image:img});
      localStorage.setItem('products_v1', JSON.stringify(products));
      renderProducts(products);
      $('pTitle').value=''; $('pPrice').value=''; $('pImage').value='';
      alert('Đã thêm sản phẩm');
    }

    function startEdit(id){ const p = products.find(x=>x.id===id); if(!p) return; $('pTitle').value = p.title; $('pPrice').value = p.price; $('pImage').value = p.image; // remove original
      products = products.filter(x=>x.id!==id); localStorage.setItem('products_v1', JSON.stringify(products)); renderProducts(products);
    }

    // search & sort
    function applyFilters(){ const q = $('q').value.toLowerCase(); let out = products.filter(p=>p.title.toLowerCase().includes(q)); const s = $('sort').value; if(s==='price-asc') out.sort((a,b)=>a.price-b.price); if(s==='price-desc') out.sort((a,b)=>b.price-a.price); renderProducts(out); }

    // reset data
    function resetData(){ if(!confirm('Reset dữ liệu về mặc định?')) return; localStorage.removeItem('products_v1'); localStorage.removeItem('cart_v1'); products = DEFAULT_PRODUCTS; cart = []; localStorage.setItem('products_v1', JSON.stringify(products)); renderProducts(products); saveCart(); updateCartUI(); }

    // init
    window.onload = ()=>{
      renderProducts(products); updateCartUI();
      $('openCart').onclick = openCart; $('closeCart').onclick = closeCart; $('checkout').onclick = checkout;
      $('toggleAdmin').onclick = toggleAdmin; $('addProduct').onclick = addOrEditProduct; $('clearStorage').onclick = resetData;
      $('q').oninput = applyFilters; $('sort').onchange = applyFilters;
    }
  </script>
</body>
</html>
