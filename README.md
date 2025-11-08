<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Phoenix NailArt — Clip‑on nails & accessories</title>
  <meta name="description" content="Phoenix NailArt — clipon nails, nail drills, dust collectors, heat lamps and over lights. Order via WhatsApp or follow on TikTok / Instagram." />
  <style>
    :root{--accent:#d63384;--muted:#666;--bg:#fcfcfd}
    *{box-sizing:border-box}
    body{font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial;margin:0;background:linear-gradient(180deg,#fff 0%,#fffaf8 100%);color:#111}
    header{display:flex;align-items:center;justify-content:space-between;padding:18px 22px;background:#fff;border-bottom:1px solid #eee;position:sticky;top:0;z-index:50}
    .logo{display:flex;align-items:center;gap:12px}
    .logo img{height:64px;width:64px;object-fit:contain;border-radius:8px}
    nav a{margin-left:14px;color:var(--muted);text-decoration:none}
    .hero{padding:44px 22px;display:flex;gap:24px;align-items:center;flex-wrap:wrap}
    .hero .left{flex:1;min-width:260px}
    h1{font-size:28px;margin:0 0 8px}
    p.lead{margin:0 0 18px;color:var(--muted)}
    .cta{display:inline-block;background:var(--accent);color:white;padding:10px 16px;border-radius:10px;text-decoration:none}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px;padding:22px}
    .card{background:white;border:1px solid #eee;padding:14px;border-radius:12px}
    .card img{width:100%;height:160px;object-fit:cover;border-radius:8px}
    .price{font-weight:700;color:#111}
    footer{padding:18px 22px;border-top:1px solid #eee;color:var(--muted)}
    .socials a{margin-right:12px;text-decoration:none;color:var(--muted)}
    .actions{display:flex;gap:8px;flex-wrap:wrap}
    .small{font-size:13px;color:var(--muted)}
    /* cart drawer */
    .cart-btn{position:fixed;right:18px;bottom:18px;background:var(--accent);color:#fff;padding:12px;border-radius:999px;box-shadow:0 6px 20px rgba(0,0,0,.12);border:none}
    .drawer{position:fixed;right:0;top:0;height:100vh;width:360px;max-width:100%;background:#fff;box-shadow:-8px 0 30px rgba(10,10,10,.08);transform:translateX(110%);transition:transform .28s ease;padding:18px}
    .drawer.open{transform:translateX(0)}
    .drawer h3{margin-top:0}
    .cart-line{display:flex;justify-content:space-between;align-items:center;padding:8px 0;border-bottom:1px dashed #eee}
    .qty{display:flex;align-items:center;gap:8px}
    .qty button{padding:4px 8px}
    @media(min-width:900px){h1{font-size:36px}}
  </style>
</head>
<body>
  <header>
    <div class="logo">
      <!-- Replace assets/logo.png with your provided logo image -->
      <img src="assets/logo.png" alt="Phoenix NailArt logo" />
      <div>
        <div style="font-weight:700">Phoenix NailArt</div>
        <div class="small">Clip‑on nails • Nail art • Tools & Care</div>
      </div>
    </div>
    <nav>
      <a href="#shop">Shop</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <div class="left">
      <h1>Clip‑on nails & professional nail accessories</h1>
      <p class="lead">Fast to apply, beautiful to wear. Shop custom clip‑on nails and pro tools: nail drills, dust collectors, heat lamps and over lights. Order direct on WhatsApp.</p>
      <div class="actions">
        <a class="cta" href="https://wa.me/27602982859?text=Hi%20Phoenix%20NailArt%2C%20I%20want%20to%20place%20an%20order">Order on WhatsApp</a>
        <a class="small" href="#shop">Browse shop</a>
      </div>
      <div style="margin-top:12px;font-size:13px;color:var(--muted)">Phone: <a href="tel:+27602982859">060 298 2859</a></div>
      <div style="margin-top:8px" class="socials">
        Follow: <a href="https://www.tiktok.com/@phoenix_nailart" target="_blank">TikTok</a> • <a href="https://www.instagram.com/phoenix_nailart" target="_blank">Instagram</a>
      </div>
    </div>
    <div style="flex:0 0 340px;min-width:260px">
      <img src="assets/hero-nails.jpg" alt="example nails" style="width:100%;border-radius:12px;object-fit:cover;max-height:360px" />
    </div>
  </section>

  <section id="shop">
    <div style="display:flex;align-items:center;justify-content:space-between;padding:16px 22px">
      <h2 style="margin:0">Shop</h2>
      <div class="small">Click "Add" then open cart to message an order</div>
    </div>
    <div class="grid" id="products"></div>
  </section>

  <button class="cart-btn" id="openCart">Cart (<span id="count">0</span>)</button>
  <aside class="drawer" id="drawer">
    <h3>Your order</h3>
    <div id="cartLines"></div>
    <div style="padding-top:14px;display:flex;justify-content:space-between;align-items:center">
      <div><strong>Total:</strong> R<span id="total">0.00</span></div>
      <div>
        <button id="whatsappOrder" class="cta">Send via WhatsApp</button>
      </div>
    </div>
    <div style="margin-top:10px;font-size:13px;color:var(--muted)">We will confirm availability and arrange payment & collection/shipping.</div>
  </aside>

  <section id="about" style="padding:22px">
    <h2>About Phoenix NailArt</h2>
    <p class="small" style="max-width:760px">Phoenix NailArt creates custom clip‑on nails with your chosen artwork ready to go. We also stock professional tools and accessories for salons and home use: nail drills, dust collectors, heat lamps and curing lights. Follow us on social media for style ideas and short videos showcasing our work.</p>
  </section>

  <section id="contact" style="padding:22px">
    <h2>Contact & links</h2>
    <p class="small">Phone / WhatsApp: <a href="https://wa.me/27602982859">060 298 2859 (WhatsApp)</a></p>
    <p class="small">TikTok: <a href="https://www.tiktok.com/@phoenix_nailart">@phoenix_nailart</a></p>
    <p class="small">Instagram: <a href="https://www.instagram.com/phoenix_nailart">@phoenix_nailart</a></p>
  </section>

  <footer>
    © <span id="year"></span> Phoenix NailArt — Built with love. Made in South Africa.
  </footer>

<script>
  // Populate year
  document.getElementById('year').textContent = new Date().getFullYear();

  // Example products (replace images in assets/ with real photos)
  const PRODUCTS = [
    {id:'clip-classic',name:'Clip‑on nails (Classic set)',price:150.00,desc:'Ready‑to‑wear classic clip‑on nails. Many sizes.',img:'assets/prod-clip1.jpg'},
    {id:'clip-art',name:'Clip‑on nails (Custom art)',price:220.00,desc:'Custom artwork — send your design or choose from our gallery.',img:'assets/prod-clip2.jpg'},
    {id:'drill',name:'Nail drill (cordless)',price:850.00,desc:'Professional variable speed drill.',img:'assets/drill.jpg'},
    {id:'dust',name:'Dust collector',price:420.00,desc:'Quiet and powerful dust extraction.',img:'assets/dust.jpg'},
    {id:'lamp',name:'Heat lamp (cure light)',price:480.00,desc:'LED curing lamp for gels and adhesives.',img:'assets/lamp.jpg'},
    {id:'overlight',name:'Over light',price:350.00,desc:'Bright over light for fine detail work.',img:'assets/overlight.jpg'}
  ];

  const productsContainer = document.getElementById('products');
  PRODUCTS.forEach(p => {
    const card = document.createElement('div'); card.className='card';
    card.innerHTML = `
      <img src="${p.img}" alt="${p.name}" />
      <h3 style="margin:10px 0 6px">${p.name}</h3>
      <div class="small">${p.desc}</div>
      <div style="margin-top:8px;display:flex;justify-content:space-between;align-items:center">
        <div class="price">R${p.price.toFixed(2)}</div>
        <div><button data-id="${p.id}" class="add">Add</button></div>
      </div>
    `;
    productsContainer.appendChild(card);
  });

  // Cart state
  const CART = {};
  function updateCount(){
    const count = Object.values(CART).reduce((s,i)=>s+i.qty,0);
    document.getElementById('count').textContent = count;
  }
  function renderCart(){
    const lines = document.getElementById('cartLines'); lines.innerHTML='';
    let total=0;
    for(const id in CART){
      const item=CART[id];
      total += item.qty*item.price;
      const div=document.createElement('div'); div.className='cart-line';
      div.innerHTML = `<div style="flex:1"><strong>${item.name}</strong><div class=\"small\">R${item.price.toFixed(2)}</div></div>
      <div class=\"qty\"> <button data-id=\"${id}\" class=\"dec\">-</button> <div>${item.qty}</div> <button data-id=\"${id}\" class=\"inc\">+</button></div>`;
      lines.appendChild(div);
    }
    document.getElementById('total').textContent = total.toFixed(2);
    updateCount();
  }

  document.addEventListener('click', e=>{
    if(e.target.matches('.add')){
      const id=e.target.dataset.id; const p=PRODUCTS.find(x=>x.id===id);
      if(!CART[id]) CART[id]={...p,qty:1}; else CART[id].qty++;
      renderCart();
    }
    if(e.target.matches('#openCart')) document.getElementById('drawer').classList.add('open');
    if(e.target.matches('#whatsappOrder')){
      // build message
      let lines=[]; let total=0;
      for(const id in CART){ const it=CART[id]; lines.push(`${it.qty} x ${it.name} — R${(it.price*it.qty).toFixed(2)}`); total+=it.price*it.qty }
      if(lines.length===0){ alert('Your cart is empty. Add items before sending an order.'); return; }
      const text = `Hello Phoenix NailArt! I would like to order:\n${lines.join('\n')}\nTotal: R${total.toFixed(2)}\nName:\nDelivery / Collection address:\nPreferred pickup time:`;
      const phone = '27602982859';
      const url = `https://wa.me/${phone}?text=${encodeURIComponent(text)}`;
      window.open(url,'_blank');
    }
    if(e.target.matches('.inc')){ const id=e.target.dataset.id; CART[id].qty++; renderCart(); }
    if(e.target.matches('.dec')){ const id=e.target.dataset.id; CART[id].qty--; if(CART[id].qty<=0) delete CART[id]; renderCart(); }
  });

  // open cart on floating button
  document.getElementById('openCart').addEventListener('click',()=>{document.getElementById('drawer').classList.toggle('open')});

  // initialize
  renderCart();
</script>

<!--
  QUICK SETUP NOTES:
  1) Replace files in /assets/:
     - logo.png  (use the logo you uploaded)
     - hero-nails.jpg, prod-clip1.jpg, prod-clip2.jpg, drill.jpg, dust.jpg, lamp.jpg, overlight.jpg
  2) If the phone or social links are different, change the WhatsApp phone number in the two places: header link and JS phone variable.
  3) To publish for free: upload this file and the assets folder to GitHub and enable GitHub Pages, or drag the folder to Netlify Drop.
  4) Payment: this site uses WhatsApp orders — you can later integrate PayFast/PayPal when ready.
-->

</body>
</html>
