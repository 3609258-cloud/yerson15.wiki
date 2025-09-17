<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Entre Gatos Cat Café — Café, tartaletas y compañía felina</title>
  <meta name="description" content="Entre Gatos Cat Café en Av. Brasil cuadra 15: café de especialidad, tartaleta de vainilla con frambuesa y momentos con gatos en un ambiente acogedor." />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&family=Inter:wght@400;500&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="topbar">
    <a class="brand" href="#inicio" aria-label="Entre Gatos Cat Café">
      <span class="logo" aria-hidden="true">🐾</span>
      <strong>Entre Gatos</strong><span class="sub"> Cat Café</span>
    </a>
    <nav class="nav">
      <a href="#menu">Menú</a>
      <a href="#gatos">Gatos</a>
      <a href="#ubicacion">Ubicación</a>
      <a class="cta" href="#contacto">Reservar</a>
    </nav>
  </header>

  <main>
    <section id="inicio" class="hero" aria-label="Sección principal">
      <div class="hero-content">
        <h1>Café, ternura y un refugio urbano</h1>
        <p>En Av. Brasil cuadra 15, disfruta café de especialidad, nuestra tartaleta de vainilla con frambuesa y la calma de la compañía felina.</p>
        <div class="hero-actions">
          <a class="btn primary" href="#menu">Ver menú</a>
          <a class="btn ghost" href="#contacto">Reservar visita</a>
        </div>
      </div>
      <div class="hero-badge" aria-hidden="true">
        <span>Nuevo</span> Lima — Jesús María
      </div>
    </section>

    <section id="propuesta" class="grid two">
      <div>
        <h2>Una experiencia para bajar revoluciones</h2>
        <p>Ambientación cálida, música suave y un área segura para interactuar con gatos. Ven a estudiar, conversar o simplemente respirar distinto.</p>
        <ul class="bullets">
          <li><strong>Calidez:</strong> iluminación amable y diseño felino elegante.</li>
          <li><strong>Gourmet:</strong> repostería artesanal y café de especialidad.</li>
          <li><strong>Conexión:</strong> momentos con gatos en un entorno cuidado.</li>
        </ul>
      </div>
      <div class="card accent">
        <h3>Postre insignia</h3>
        <p><strong>Tartaleta de vainilla con frambuesa</strong>: base crujiente, crema suave y toque ácido de fruta fresca.</p>
        <div class="tagline">Dulce, equilibrada y memorable.</div>
      </div>
    </section>

    <section id="menu" class="menu">
      <h2>Menú</h2>
      <div class="menu-grid">
        <article class="item">
          <h3>Tartaleta vainilla & frambuesa</h3>
          <p>Firma de la casa. Hecha al día.</p>
          <span class="price">S/ 14</span>
        </article>
        <article class="item">
          <h3>Café de especialidad</h3>
          <p>Espresso, americano, latte, capuccino.</p>
          <span class="price">S/ 8–12</span>
        </article>
        <article class="item">
          <h3>Infusiones & cold brew</h3>
          <p>Alternativas suaves y refrescantes.</p>
          <span class="price">S/ 9–13</span>
        </article>
        <article class="item">
          <h3>Cookies & brownies</h3>
          <p>Recién horneados, opción sin azúcar.</p>
          <span class="price">S/ 7–10</span>
        </article>
      </div>
      <p class="note">Consulta opciones veganas o sin lactosa en caja.</p>
    </section>

    <section id="gatos" class="cats">
      <h2>Nuestros gatos</h2>
      <div class="cats-grid">
        <figure class="cat-card">
          <div class="cat-avatar" aria-hidden="true">🐱</div>
          <figcaption>
            <strong>Luna</strong>
            <p>Curiosa y tranquila. Ama las ventanas.</p>
          </figcaption>
        </figure>
        <figure class="cat-card">
          <div class="cat-avatar" aria-hidden="true">🐈</div>
          <figcaption>
            <strong>Mateo</strong>
            <p>Juguetón, perfecto para selfies.</p>
          </figcaption>
        </figure>
        <figure class="cat-card">
          <div class="cat-avatar" aria-hidden="true">😺</div>
          <figcaption>
            <strong>Nina</strong>
            <p>Ronronea con caricias suaves.</p>
          </figcaption>
        </figure>
      </div>
      <p class="rules">
        <strong>Normas:</strong> manos limpias, no flash, respetar descanso. El bienestar felino es primero.
      </p>
    </section>

    <section id="ubicacion" class="location">
      <h2>Ubicación y horarios</h2>
      <div class="grid two">
        <div>
          <p><strong>Dirección:</strong> Av. Brasil, cuadra 15 — Jesús María, Lima.</p>
          <p><strong>Horario:</strong> Lun–Sáb 10:00–20:00, Dom 11:00–19:00.</p>
          <p><strong>Contacto:</strong> +51 9XX XXX XXX · entregatos@cafe.pe</p>
          <a class="btn small" href="#contacto">Reservar ahora</a>
        </div>
        <div class="map-placeholder" role="img" aria-label="Mapa cercano Av. Brasil cuadra 15">
          Mapa aquí
        </div>
      </div>
    </section>

    <section id="contacto" class="contact">
      <h2>Reserva tu visita</h2>
      <form class="form" onsubmit="return reservar(event)">
        <label>
          <span>Nombre</span>
          <input type="text" name="nombre" required />
        </label>
        <label>
          <span>Correo</span>
          <input type="email" name="correo" required />
        </label>
        <label>
          <span>Fecha</span>
          <input type="date" name="fecha" required />
        </label>
        <label>
          <span>Hora</span>
          <input type="time" name="hora" required />
        </label>
        <button class="btn primary" type="submit">Enviar</button>
        <p class="form-hint">Recibirás confirmación por correo.</p>
      </form>
    </section>
  </main>

  <footer class="footer">
    <p>© <span id="y"></span> Entre Gatos Cat Café · Hecho con cariño en Lima</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
:root{
  --bg:#0f0a1f;      /* púrpura oscuro profundo */
  --bg-2:#1a1433;
  --accent:#7b5cd6;  /* púrpura acento elegante */
  --accent-2:#b39af6;
  --text:#f7f7fb;    /* blanco cálido */
  --muted:#cfc9e8;
  --ok:#2ecc71;
  --warn:#ffb703;
}

*{box-sizing:border-box}
html,body{margin:0;padding:0}
body{
  font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;
  color:var(--text);
  background:linear-gradient(180deg,var(--bg) 0%, var(--bg-2) 100%);
  line-height:1.6;
}

/* topbar */
.topbar{
  position:sticky; top:0; z-index:50;
  display:flex; align-items:center; justify-content:space-between;
  padding:12px 20px; background:rgba(15,10,31,.7); backdrop-filter: blur(8px);
  border-bottom:1px solid rgba(255,255,255,.08);
}
.brand{display:flex; align-items:center; gap:10px; color:var(--text); text-decoration:none}
.brand .logo{font-size:22px}
.brand strong{font-family:Poppins, Inter, sans-serif; letter-spacing:.4px}
.brand .sub{opacity:.8; margin-left:4px; font-weight:500}

.nav a{
  color:var(--text); text-decoration:none; margin-left:16px; font-weight:500;
  padding:6px 10px; border-radius:8px; transition:.2s;
}
.nav a:hover{background:rgba(255,255,255,.08)}
.nav .cta{background:var(--accent); color:#120c24}
.nav .cta:hover{background:var(--accent-2)}

/* hero */
.hero{
  padding:80px 20px 60px; text-align:left; position:relative; overflow:hidden;
}
.hero-content{max-width:880px; margin:0 auto}
h1{
  font-family:Poppins, Inter, sans-serif; font-weight:600; font-size:44px; line-height:1.15; margin:0 0 10px;
}
p{margin:0 0 12px}
.hero-actions{display:flex; gap:12px; margin-top:16px}
.btn{
  display:inline-block; border:1px solid rgba(255,255,255,.2);
  padding:10px 16px; border-radius:10px; color:var(--text); text-decoration:none; font-weight:600;
}
.btn.primary{background:var(--accent); color:#120c24; border-color:transparent}
.btn.primary:hover{background:var(--accent-2)}
.btn.ghost:hover{background:rgba(255,255,255,.08)}
.btn.small{padding:8px 12px; font-size:14px}

.hero-badge{
  position:absolute; right:20px; top:90px; background:rgba(123,92,214,.12);
  border:1px solid rgba(123,92,214,.35); color:var(--accent-2);
  padding:8px 12px; border-radius:999px; font-size:14px;
}
section{padding:50px 20px}
.grid.two{display:grid; grid-template-columns:1.2fr .8fr; gap:24px; max-width:1100px; margin:0 auto}
@media (max-width:860px){.grid.two{grid-template-columns:1fr}}

.bullets{list-style:none; padding:0; margin:14px 0 0}
.bullets li{margin:10px 0}
.bullets strong{color:var(--accent-2)}

.card{
  background:rgba(255,255,255,.04);
  border:1px solid rgba(255,255,255,.08);
  border-radius:14px;
  padding:18px;
}
.card.accent{border-color:rgba(123,92,214,.35)}
.card .tagline{margin-top:10px; color:var(--muted)}

/* menú */
.menu{max-width:1100px; margin:0 auto}
.menu-grid{
  display:grid; grid-template-columns:repeat(4,1fr); gap:16px; margin-top:16px;
}
@media (max-width:980px){.menu-grid{grid-template-columns:repeat(2,1fr)}}
@media (max-width:560px){.menu-grid{grid-template-columns:1fr}}
.item{
  padding:16px; border-radius:12px;
  background:linear-gradient(180deg, rgba(255,255,255,.05), rgba(255,255,255,.02));
  border:1px solid rgba(255,255,255,.08);
}
.item h3{margin:0 0 6px; font-family:Poppins, Inter, sans-serif}
.price{display:inline-block; margin-top:8px; font-weight:700; color:var(--accent-2)}
.note{margin-top:10px; color:var(--muted)}

/* gatos */
.cats{max-width:1100px; margin:0 auto}
.cats-grid{display:grid; grid-template-columns:repeat(3,1fr); gap:14px; margin-top:16px}
@media (max-width:860px){.cats-grid{grid-template-columns:1fr 1fr}}
@media (max-width:560px){.cats-grid{grid-template-columns:1fr}}
.cat-card{
  display:flex; align-items:center; gap:12px; padding:12px; border-radius:12px;
  background:rgba(255,255,255,.04); border:1px solid rgba(255,255,255,.08);
}
.cat-avatar{font-size:28px}
.rules{margin-top:10px; color:var(--muted)}

/* ubicación */
.location{max-width:1100px; margin:0 auto}
.map-placeholder{
  height:180px; border-radius:12px; display:flex; align-items:center; justify-content:center;
  background:repeating-linear-gradient(45deg, rgba(123,92,214,.18), rgba(123,92,214,.18) 10px, rgba(255,255,255,.04) 10px, rgba(255,255,255,.04) 20px);
  color:var(--muted); border:1px dashed rgba(255,255,255,.2);
}

/* contacto */
.contact{max-width:800px; margin:0 auto}
.form{display:grid; grid-template-columns:1fr 1fr; gap:12px; margin-top:12px}
.form label{display:flex; flex-direction:column; gap:6px}
.form input{
  background:rgba(255,255,255,.06); border:1px solid rgba(255,255,255,.12); color:var(--text);
  padding:10px 12px; border-radius:10px; outline:none;
}
.form input:focus{border-color:var(--accent)}
.form .form-hint{grid-column:1 / -1; color:var(--muted)}
.form button{grid-column:1 / -1; justify-self:start}
@media (max-width:560px){.form{grid-template-columns:1fr}}

.footer{
  padding:30px 20px; text-align:center; color:var(--muted);
  border-top:1px solid rgba(255,255,255,.08); margin-top:20px;
}

/* títulos secundarios */
h2,h3{font-family:Poppins, Inter, sans-serif; margin:0 0 10px}
function reservar(e){
  e.preventDefault();
  const data = Object.fromEntries(new FormData(e.target).entries());
  const { nombre, correo, fecha, hora } = data;
  const ok = nombre && correo && fecha && hora;
  if(ok){
    alert(`Gracias, ${nombre}. Tu reserva para el ${fecha} a las ${hora} fue registrada. Te escribiremos a ${correo}.`);
    e.target.reset();
  }else{
    alert('Por favor completa todos los campos.');
  }
  return false;
}

document.getElementById('y').textContent = new Date().getFullYear();
