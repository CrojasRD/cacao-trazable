# Huella de Cacao — Trazabilidad con QR (marca ficticia)

Bitácora del proyecto. Autor: Carlos Alberto Rojas Domínguez.

## Dirección publicada
- Vercel (dominio de pruebas, principal): https://cacao-trazable.vercel.app/ — equipo Ventas; se despliega solo con cada push a `main`.
- GitHub Pages (respaldo): https://crojasrd.github.io/cacao-trazable/
- Repositorio: https://github.com/CrojasRD/cacao-trazable

## Qué es
App web de un solo archivo (`index.html`) para seguir un lote de cacao desde la finca
hasta el país de destino. Cada etapa se guarda como un "bloque" encadenado al anterior
con una huella SHA-256, igual que en una blockchain. Cada lote genera un código QR.

## Etapas registradas
Cultivo → Cosecha → Fermentación → Secado → Acopio y venta → Transformación →
Exportación → Llegada a destino. Cada una guarda fecha, responsable, documento/NIT,
lugar y datos técnicos propios (kg, humedad, precio, puerto, destino, contenedor…).

## Cómo usarla
1. Abrir `index.html` en Chrome o Edge.
2. "Cargar lote de ejemplo" para ver un lote completo (Dibulla → Maicao → Santa Marta → Hamburgo).
3. "Registrar etapa" para agregar etapas a lotes propios.
4. "Trazabilidad y QR": ver la línea de tiempo, la verificación y descargar o imprimir el QR.
5. "Simular manipulación" muestra cómo la cadena detecta un dato alterado (para la exposición).

## Para que el QR funcione en un celular
El QR contiene el lote completo comprimido más las huellas, y abre esta misma página.
Hay que publicar `index.html` en internet (por ejemplo GitHub Pages o Netlify, gratis)
y escribir esa dirección en el campo "Dirección pública" antes de generar el QR.

## Decisiones
- 2026-10-27 — Sin servidor ni base de datos: los datos viven en el navegador
  (localStorage) y viajan dentro del QR. Suficiente para la demostración académica.
- 2026-10-27 — El QR lleva los datos, los primeros 8 caracteres de cada huella y la
  huella final completa; al abrirlo se recalcula toda la cadena y se compara.
- 2026-10-27 — Alcance: es una cadena de hashes, no una blockchain distribuida. En
  producción se anclarían las huellas en una red pública (Polygon/Ethereum) o
  permisionada (Hyperledger Fabric).
- 2026-10-27 — Publicada en GitHub Pages; el lote de ejemplo se carga solo si el
  navegador no tiene lotes guardados, para que la página nunca se vea vacía.
- 2026-10-27 — Logo MA&CAO, modo claro/oscuro, lote de ejemplo en Ecuador (Vinces → Guayaquil → Hamburgo).
- 2026-10-27 — Desplegada en Vercel (equipo Ventas); los QR generados fuera de un sitio web apuntan a cacao-trazable.vercel.app.
- 2026-10-27 — Vistas por actor al escanear (comprador/importador, entidad de control, productor),
  verificaciones automáticas para control (integridad, fechas, geolocalización UE 2023/1115,
  humedad NTE INEN 176, balance de kilos, DAE/contenedor), etiquetas de sacos con QR propio
  (`&s=N&n=TOTAL` en el enlace) y 14 lotes de ejemplo (001–014), algunos con fallas a propósito.
- 2026-10-27 — Códigos de trazabilidad alineados con la presentación: productor PRD-provincia-nº,
  guía de compra COM-año-nº, lote MAC-EC-año-nº, saco lote-Snn, contenedor ISO 6346 con dígito de
  control calculado y verificado (ej. MSCU 000014-1), precinto y recepción REC-puerto-año-nº.
  Los lotes de ejemplo se regeneran al cambiar VERSION_EJEMPLOS; los lotes propios no se tocan.
- 2026-10-28 — Acceso por rol: el precio pagado al productor se sella con huella con sal y viaja
  cifrado (AES-GCM, clave derivada con PBKDF2) dentro del QR, una copia por rol. El comprador no lo
  ve; productor y entidad de control entran con su clave. Claves de demostración:
  productor `FINCA-2026`, control `CONTROL-2026` (se cambian en la pestaña Lotes).
- 2026-12-03 — Calificación de calidad por lote (A/B/C, puntaje de 100: prueba de corte 40,
  humedad 25, fermentación 15, geolocalización 10, certificación 10). Mapa de fincas proveedoras
  (Leaflet + OpenStreetMap) coloreado por calidad. Pestaña «Precios y ofertas» para publicar el
  precio del día y aceptar ofertas (al aceptar se asigna guía COM y se abre el lote). Portal del
  productor (clave de productor): precio del día y cómo subir su calidad, vender cacao con precio
  estimado, mis cultivos (parcelas con GPS y labores) y mis ventas. Todo vive en el navegador
  (prototipo); en producción iría en un servidor con usuarios por finca.
- 2026-12-05 — Portal del comprador (clave `COMPRA-2026`): lotes disponibles en bodega con
  calidad y precio FOB por tonelada, pedidos (FOB Guayaquil o CIF, con muestra opcional), mis
  embarques con contenedor, DAE y documentos (incluida la declaración de geolocalización UE) y
  confirmación de recepción que agrega el último bloque de la cadena. La empresa publica precios
  FOB y confirma pedidos (asigna contrato CTR-año-nº).
- 2026-12-05 — Caso integrador final: la plataforma pasa a la marca ficticia «Huella de Cacao»
  («Cada saco cuenta su historia»), con símbolo propio, colores dorado y café, y lotes HDC-EC-año-nº.
  Se quitó el logo y el nombre de la empresa real. Los lotes viejos (prefijo anterior) se borran
  al cargar. El testigo interno del cifrado no cambió, para que los QR ya impresos sigan funcionando.
  El portal del comprador ahora explica cómo se califica la calidad y muestra su detalle por lote.
- 2026-12-05 — Pestaña «Plan de lanzamiento» con las 8 partes del Caso integrador final
  (diagnóstico, segmento y posicionamiento, producto y portafolio, precio, canales, comunicación y
  marca, presupuesto y cronograma, KPIs y riesgos). Los precios y los KPIs se leen en vivo de la
  plataforma. Presupuesto del año 1: USD 84.700 (estimaciones del grupo). Se expone con la página,
  sin diapositivas.
- 2026-12-05 — 6 lotes nuevos en bodega (HDC-EC-2026-015 a 020; total 20 lotes y 20 fincas,
  con Orellana). El comprador puede hacer pedidos por especificación (variedad, calidad mínima,
  kilos) sin lote; al confirmar, la plataforma asigna un lote disponible que cumpla. Pedidos de
  ejemplo para Zúrich, Ámsterdam, Hamburgo y Génova. El mapa muestra zona (Costa/Amazonía y
  provincia), altitud, superficie, variedad y certificación de cada finca.
- Los nombres del lote de ejemplo son ficticios.
