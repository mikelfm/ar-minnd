MINND · Tarjeta KINETIC·DFMA · Experiencia de realidad aumentada
================================================================

Qué hay en esta carpeta
- index.html ............ la experiencia (abre la cámara, reconoce el frontis (la cara con el logo y el QR) y monta la casa como holograma)
- targets/tarjeta-frontis.mind ... lo que la cámara busca: el frontis de la tarjeta (logo + QR a mikelfm.github.io/ar-minnd; se cambia a ar.minnd.cl cuando el dominio esté listo)
- img/ ................... frontis y reverso en madera, imagen del frontis para imprimir pruebas, logo
- prueba-impresion.html ......... hoja para imprimir el reverso a tamaño real
- js/ ................... three.js r160 y MindAR 1.2.5 (licencia MIT, copias locales: no depende de otros servidores)

Publicar (gratis, con https, que la cámara exige)
1. Crea una cuenta en github.com y un repositorio público (por ejemplo "ar-minnd").
2. "Add file" > "Upload files": arrastra TODO el contenido de esta carpeta (no la carpeta) y confirma.
3. Settings > Pages > Source: "Deploy from a branch", rama main, carpeta / (root). Guarda.
   En 1–2 minutos queda en https://TU-USUARIO.github.io/ar-minnd/  -> pruébala ahí.
4. Dominio propio (el QR apunta a https://mikelfm.github.io/ar-minnd; se cambia a ar.minnd.cl cuando el dominio esté listo):
   - En Settings > Pages > Custom domain escribe ar.minnd.cl y guarda.
   - Donde administras el DNS de minnd.cl, crea un registro CNAME: nombre "ar", valor "TU-USUARIO.github.io".
   - Cuando GitHub lo valide, activa "Enforce HTTPS".

NFC (NTAG213)
- Con la app gratuita "NFC Tools" (Android o iPhone): Escribir > Agregar registro > URL:
  https://ar.minnd.cl/?n=014#contacto     (cambia 014 por el número de cada tarjeta)
  Al acercar el celular se abre la ficha de contacto con el número de esa tarjeta.

Ajustes en index.html (sección "Configuración")
- whatsapp: tu número solo con dígitos (ej. 569XXXXXXXX). Vacío = no aparece el botón.

Importante
- Si cambias cualquier cosa del grabado del frontis (texto, QR, posición), hay que volver a generar
  targets/tarjeta-reverso.mind; si no, la cámara no la reconocerá igual de bien.
- Prueba primero con la hoja impresa, luego con la tarjeta grabada: la veta de la madera y el contraste
  del grabado influyen. Un grabado oscuro y parejo funciona mejor.
