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
