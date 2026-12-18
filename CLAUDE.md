# Hellfish Paintball — sitio web

Sitio de **Hellfish Paintball SpA**, campo de paintball en el bosque del Cajón del Maipo.
Publicado en **https://paintballhellfish.cl** con GitHub Pages desde la rama `main`
(carpeta raíz). Cada push a `main` publica la web en 1–2 minutos.

## Cómo trabajar con el dueño

- Escribe siempre en **español**, con lenguaje simple y sin tecnicismos: el dueño no programa.
- Para pasos que haga él (GitHub, Cloudflare, NIC Chile), da instrucciones numeradas;
  si lo pide, prepara una imagen con los pasos marcados.
- Al terminar un cambio, resume qué cambió, en qué parte de la página y cómo se ve el
  mensaje de WhatsApp si se tocó la reserva.
- Si algo es ambiguo, elige lo más lógico, hazlo y avisa la decisión al final.

## Datos del negocio

- WhatsApp: +56 9 7883 4619 (`https://wa.me/56978834619`)
- Instagram: @paintball_hellfish (`https://www.instagram.com/paintball_hellfish`)
- Dirección: Cam. Al Volcán 16989, San José de Maipo, Región Metropolitana
- Correo del negocio: Hellfishp@gmail.com
- Titular: Hellfish Paintball SpA, RUT 78.050.075-1
- Banco Santander, cuenta corriente 0-000-3788339-5 (se muestra en la web para el abono)

## Reglas del negocio (reflejadas en la web)

- **Reservas solo por WhatsApp.** No hay pago en línea en la página: el botón
  "Reservar por WhatsApp" arma un mensaje con pack, personas, fecha, turno, valor
  referencial, abono y bloques. No agregar pagos con tarjeta salvo que el dueño lo pida.
- **Abono del 50%** para reservar; el otro 50% se paga el día del juego. Si se suma o se
  baja gente, se ajusta el total. Los datos bancarios están visibles bajo el formulario.
- **Partidas de 1 h 30**, máximo **20 jugadores por partida**, hasta **90 personas** en
  partidas separadas (ej.: 60 personas = 3 bloques).
- **Horarios:** día 9:00–18:00 (bloques 9:00, 10:30, 12:00, 13:30, 15:00, 16:30);
  nocturno 20:30–23:00 (un bloque a las 20:30).
- **Edades:** paintball desde 14 años; niños de 10–11 con consentimiento del apoderado;
  hidrogel para niños de 6 a 12 años. El turno nocturno es solo para adultos.
- El calendario solo registra la fecha preferida: **no mostrar ocupación inventada**.
- **No inventar reseñas.** La sección de reseñas solo muestra reseñas reales de Google
  que entregue el dueño (array `REVS`); si está vacío, se ve solo el botón a Google Maps.
- No agregar textos tipo "ejemplo" o "prototipo": la web es la oficial.

## Dónde está cada cosa en `index.html`

Todo el sitio está en `index.html` (HTML, CSS y JS en un solo archivo).

- `PACKS` y `KIDS` (JS): packs con `n` nombre, `p` precio por persona, `inc` lo que
  incluye, `ic` íconos, `night:1` solo turno nocturno, `kid:1` packs de niños,
  `tag` etiqueta destacada. `EQ` es el texto del equipo completo.
- `BANK`: datos bancarios mostrados en la sección de reserva.
- `SLOTS`, `NIGHT`, `MAXP` (90), `PER` (20): turnos y límites de jugadores.
- `WA`: número de WhatsApp para las reservas.
- `REVS`: reseñas reales de Google (formato `{t:'texto',a:'Nombre',d:'hace 2 meses',s:5}`).
- Secciones (por `id`): `inicio`, `nosotros`, `packs`, `ninos`, `seguridad`, `galeria`,
  `eventos`, `reservar`, `resenas`, `ubicacion`, `faq`. El menú lateral (`#dw`) enlaza a todas.
- La clase `.dw` la usan los días de la semana del calendario; el menú lateral usa `.sd`.
- Al cambiar la cantidad de packs, actualizar el número en la portada ("10 packs").
- **Idiomas (español, inglés, portugués y ruso):** selector con el globo en la cabecera (`#lgb`).
  El español está escrito en el HTML; las traducciones están en `TX` (filas
  `[español, inglés, portugués, ruso]`) y los textos que arma el JS en `D`. Se busca el texto
  en español tal cual, así que **al cambiar o agregar un texto en español hay que
  actualizar o agregar su fila en `TX`** (si no, ese texto queda en español en los otros
  idiomas). El idioma elegido se guarda en el navegador y también funciona `?lang=en` /
  `?lang=pt` / `?lang=ru` en la dirección. El mensaje de WhatsApp siempre va en español, con una línea
  `Idioma: inglés/portugués` para que el dueño sepa en qué idioma responder.

Otros archivos: `robots.txt` y `sitemap.xml` (para Google), `logo.png`, `portada.jpg` (día), `noche.jpg` (noche), `CNAME`
(dominio; **no borrar**), `_config.yml` (evita publicar estos .md como páginas).

## Proceso para cada cambio

1. `git pull` de `main` antes de editar.
2. Editar `index.html` (o agregar imágenes optimizadas, JPG ~1800 px de ancho).
3. Probar con Playwright (Chromium ya instalado) en 1366×850 y en iPhone 13:
   sin errores de consola, sin scroll horizontal (`scrollWidth` igual al ancho),
   y simular una reserva revisando el mensaje de WhatsApp (sobrescribir `window.open`).
   **Guardar capturas fuera del repositorio** (no dejar PNG de prueba en la carpeta).
4. Commit con mensaje en español y push a `main`.
5. Esperar que el workflow "pages build and deployment" termine con éxito
   (`gh api repos/hellfishp/paintballhellfish/actions/runs`) y recién entonces avisar.

## Dominio e infraestructura

- Dominio `paintballhellfish.cl` en NIC Chile (clientes.nic.cl), vence el **13/12/2028**.
- DNS en Cloudflare (servidores nataly/vicky.ns.cloudflare.com). Registros: 4 A `@` a
  185.199.108–111.153 y CNAME `www` → `hellfishp.github.io`, todos **"DNS only" (nube gris)**;
  con proxy naranja GitHub pierde el certificado HTTPS.
- GitHub Pages: custom domain `paintballhellfish.cl`, Enforce HTTPS activado.

## Pendientes conocidos

- Confirmar con Freddy (Ecoparque) los precios de "Paintball + canopy + piscina" ($26.000)
  y "Paintball + camping" ($28.000); por ahora se muestran como oficiales.
- Agregar reseñas reales de Google cuando el dueño las entregue.
- Agregar más fotos a la galería (partidas, grupos, piscina, canopy, camping).
- Completar "Quiénes somos" con la historia real del negocio.
- Confirmar si el hidrogel para niños dura 1 h 30 y si hay un segundo bloque nocturno.
