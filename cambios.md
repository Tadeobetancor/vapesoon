### [diseño] Carrito fluido: elegir cable no suma, animación al sumar y botón siempre a la vista — index.html
- **Técnico:** en el carrito, tocar USB-C / Lightning solo marca el cable; la tarjeta suma (✓ → el bloque Apple se pliega → el producto entra con ctNewIn → el total cuenta hasta el nuevo valor). El cambio de total también se anima al quitar. #cartSheet con alto fijo (flex column) y "Continuar compra" sticky abajo; espaciados más compactos para que 1–2 productos entren sin scroll.
- **En simple:** el carrito ya no salta ni se redibuja de golpe, y el botón para seguir la compra se ve siempre sin bajar.
- **Pasos:** sumar un vape → abrir carrito → elegir Lightning → tocar la tarjeta del cargador.

### [diseño] Carrito nuevo y pantalla THC con humo — index.html
- **Técnico:** carrito sin el título "Tu carrito"; productos + "N productos · Envío · TOTAL" en un recuadro (.cart-ticket); debajo la PROMO ("+1 vape y ahorrás") y "Sumar algo más (opcional)" con Apple (tocar la tarjeta suma; cargador con USB-C / Lightning); fotos de Apple parejas; luz que pasa en "Continuar compra". Pantalla general THC: fondo oscuro con humo verde y título neón (Anton), sin emojis; la ficha de cada producto THC no cambia.
- **En simple:** el carrito muestra claro qué comprás y cuánto pagás, y lo opcional va aparte. La pantalla de THC se ve más oscura y con onda neón.
- **Pasos:** abrir el carrito con un vape → ver el recuadro con el total → tocar AirPods para sumarlo.

### [arreglo] Cargador: vuelven "Comprar ahora" y "Agregar al carrito" — index.html
- Técnico: singleVariant = toda tarjeta Apple en stock; si hay variantes, chips (USB-C / Lightning) arriba de los botones; cardVariant() toma el elegido.
- En simple: el cargador se compra desde la tarjeta eligiendo el cable.
- Pasos: tarjeta → chips → botones → probar → subir.

### [stock] Stock 01/01 (tarde) — index.html
- Técnico: Dozo Watermelon Skittlez 2→1, sin Rainbow Ropes.
- En simple: se vendieron 2 Dozo.
- Pasos: lista de stock → comparar → editar → subir.

### [stock] Stock 01/01 — index.html
- Técnico: Ice King outOfStock; LUMA queda Blue Mint + Menthol (2); Dozo sin Jolly Rancher; AirPods 2→1; Battery 3→2; Cargador en 2 variantes (cable USB-C 1, cable Lightning 2).
- En simple: se vendieron 5 vapes, 1 Dozo, 1 AirPods, 1 Battery y cargadores; el cargador ahora se elige por tipo de cable.
- Pasos: lista de stock → comparar → editar → probar → subir.

### [stock] Stock 31/12 — index.html
- Técnico: Ice King Baja Splash 2→1; LUMA sin Cherry Ice ni Juicy Peach Ice (6); EBCREATE sin Pineapple Pom (6).
- En simple: se vendieron 4 vapes (1 Ice King, 2 LUMA, 1 EBCREATE).
- Pasos: lista de stock → comparar → editar → probar → subir.

### [stock] Stock 30/12 (noche) — index.html
- Técnico: Sweet King outOfStock; LUMA sin Grape Ice (8); EBCREATE Sour Apple 3→2, Tropical Baja→Winter Mint 2 (7); Cargador Apple 7→6.
- En simple: se vendieron 1 Sweet King, 1 LUMA, 1 EBCREATE y 1 cargador.
- Pasos: lista de stock → comparar → editar → probar → subir.

### [stock] Stock 30/12: 7 vapes + 1 Torch vendidos, Boost Mix agotado — index.html
- **Técnico:** Ice King solo Baja Splash 2 (el Double Apple estaba mal anotado); EBCREATE Tropical Baja 2→1, Winter Mint 2→1; LUMA sin Icy Melon ni Strawberry Ice; Boost Mix `outOfStock:true, flavors:[]`; Torch Star Berry 3→2.
- **En simple:** se vendieron 7 vapes y un Torch; el Boost Mix se agotó.
- **Pasos:** lista del dueño → página → panel → catálogo y videos.

### [precio+diseño] Boost Mix fuera de promo, LUMA primero, borde trabado — index.html
- **Técnico:** Boost Mix sin `originalPrice/promo/promoOrder` ($29.500, `comboOff:0`). LUMA `promoOrder:1`, EBCREATE `promoOrder:2`. Nuevo `html.nospin` (sin `CSS.registerProperty`) + `html.lite`: los bordes que giran (`::after` con `--spin`) pasan a un degradé parejo con `ringBreath` (opacidad).
- **En simple:** el Boost Mix ya no es promo (sigue a $29.500, sin descuento por 2 para no perder). En promos sale primero el LUMA. En los celulares donde el brillo del borde se quedaba trabado y muy fuerte, ahora es un borde suave que late.
- **Pasos:** pedido del dueño → página → panel → catálogo.

### [precio] LUMA 40K en promo a $26.500 — index.html
- **Técnico:** LUMA 40K `price:26500, originalPrice:28000, promo:true, promoOrder:3, comboOff:0`. No va a la cartelera.
- **En simple:** el LUMA (11 sabores) pasa a promo: $26.500 fijo, tachado $28.000. Peor caso con el pase: +$550.
- **Pasos:** pedido del dueño → página → panel de socios → catálogo.

### [stock] Phenom agotado — index.html
- **Técnico:** Phenom `outOfStock:true`, Ice Cream Cake stock 0 (se oculta del carrusel THC, igual que Shroomz).
- **En simple:** se vendió el último Phenom; deja de mostrarse.
- **Pasos:** lista de stock del dueño → página → panel de socios → catálogo THC.

### [stock] Stock 28/12 (noche): 10 vapes vendidos, Summer agotado — index.html
- **Técnico:** Ice King Double Apple 3→1 y Baja Splash 2→1; ELFBAR SUMMER `outOfStock:true, flavors:[]`; EBCREATE sin Strawberry Raspberry Frost; LUMA Strawberry Ice 2→1; Boost Mix Icy Mint 3→1, Raspberry+Watermelon 2→1, sin Strawberry Grape + Kiwi Watermelon; Dozo Watermelon Skittlez 3→2.
- **En simple:** se vendieron 10 vapes y un Dozo; el Summer se agotó.
- **Pasos:** lista de stock del dueño → página → panel de socios → catálogo y videos.

### [stock] Stock 28/12 (tarde) — index.html
- Técnico: Ice King sin Watermelon ni Strawberry (DA 3, BS 2). Summer 1. EBCREATE 11 (sin Blackberry Grape ni Golden Berry; PP 1, SB 1). LUMA 12 (sin Icy Mint ni Watermelon; SI 2). V500 `outOfStock:true`. Boost Mix 7 (Icy Mint + Peach Grape 3, Raspberry + Watermelon 2, Strawberry Grape + Kiwi Watermelon 1, Strawberry Lemon + Grape 1). Dozo sin Sour Headbandz. AirPods 2.
- En simple: se vendieron 18 vapes, 1 Dozo y 1 AirPods.
- Pasos: sin cambio.

### [precio] LUMA a $28.000 y Boost Mix a $29.500 (por el flete) — index.html
- Técnico: LUMA 40K price 28000 (2 × $26.500). IGNITE BOOST MIX price 29500, sigue promo (tachado $32.000, -8%, sin combo). Con flete ($714 por vape) ninguno de los dos pierde en el peor caso.
- En simple: el LUMA sale $28.000 ($26.500 c/u llevando 2) y el Boost Mix $29.500 en promo.
- Pasos: sin cambio.

### [stock] V500: se vendieron Blueberry Ice y Pineapple Mango — index.html
- Técnico: IGNITE V500 queda solo con Strawberry Banana 1 (se vendieron los otros 2). Cuentan como ventas en el sistema de economía.
- En simple: del V500 solo hay Strawberry Banana.
- Pasos: sin cambio.

### [precio] IGNITE V500 a $32.500 — index.html
- Técnico: IGNITE V500 price 32500 (combo normal: 2 × $31.000). Con el dólar real ($1.780) el costo es $24.386: peor caso +$414 (antes +$14).
- En simple: el V500 sale $32.500, o $31.000 cada uno llevando 2.
- Pasos: sin cambio.

### [stock] Stock 28/12 (lista + caja S13071) — index.html
- Técnico: Ice King Watermelon 4→3, Strawberry 4→1, Double Apple 4→3 (Baja Splash 2). EBCREATE +Blackberry Grape 1, Tropical Baja 1→2 (reservados que volvieron) → 16. Phenom Ice Cream Cake 2→1. Dozo x Torch Rainbow Grapes 2→1. LUMA, V500, Boost Mix, Apple sin cambio.
- En simple: se vendieron 5 Ice King, 1 Phenom y 1 Torch; volvieron 2 EBCREATE que estaban reservados.
- Pasos: sin cambio.

### [precio] Una sola regla para "llevando 2" — index.html
- Técnico: IGNITE BOOST MIX `comboOff:0` (precio fijo $28.500, muestra "🔥 Precio promo"). ELFBAR ICE KING sin `comboOff` → combo normal ($3.000 cada 2: 2 × $28.000).
- En simple: las promos (EBCREATE y Boost Mix) tienen un solo precio. Todo lo demás, llevando 2, sale $1.500 menos cada uno.
- Pasos: sin cambio.

### [diseño] Boost Mix fuera de la cartelera — index.html
- Técnico: IGNITE BOOST MIX sin `cartel` (sigue promo:true, promoOrder 2, tachado $32.000, comboOff 1000). Cartelera: EBCREATE + Ice King.
- En simple: arriba de todo quedan solo el EBCREATE y el Ice King. El Boost Mix sigue en promo en la lista.
- Pasos: sin cambio.

### [precio] Precios nuevos 28/12 (más ganancia, ninguno pierde en el peor caso) — index.html
- Técnico: Ice King 29500 sin promo (saca originalPrice/promo/promoOrder/listPromo, queda en la cartelera, comboOff 2000). LUMA 40K 27000. EBCREATE 19000 promo (tachado 23500, comboOff 0). V500 32000. Boost Mix 28500 PROMO (tachado 32000, promoOrder 2, comboOff 1000, cartel order 2 listPromo, cinta 🔥 PROMO). Blacksheep 55K 30000. Summer y Sweet King siguen en liquidación igual.
- En simple: suben los precios para ganar más. Promos: EBCREATE $19.000 y Boost Mix $28.500 (2 × $28.000). Ninguno pierde plata aunque lleven 2 y usen el 20% del pase.
- Pasos: sin cambio.

### [stock] Llega la compra S13071 (35 vapes) — index.html
- Técnico: LUMA 40K vuelve con 13 sabores (15), EBCREATE +6 (Golden Berry, Pineapple Pom, Strawberry Raspberry Frost, Tropical Baja, Winter Mint ×2 → 14), V500 vuelve con 3, Boost Mix vuelve con 9 sabores (11; en la cotización "IGNITE VMIX 40K NEW").
- En simple: volvieron el LUMA, el V500 y el Boost Mix, y hay más EBCREATE.
- Pasos: sin cambio.

### [precio] EBCREATE a $17.000, sin "Llevando 2" — index.html
- Técnico: EBCREATE BC PRO price 17000, `comboOff:0` (sin descuento por 2). Sigue con $23.500 tachado (-28%), como promo arriba en la lista y en la cartelera.
- En simple: el EBCREATE sale $17.000 cada uno, aunque lleven 2.
- Pasos: sin cambio.

### [diseño] Fotos nuevas del Dozo x Torch — index.html, img/productos/(sm/)dozo_torch.webp, img/productos/(sm/)dozo_torch_escena.webp
- Técnico: escena = recorte 706:830 de la escena del video (torch_escena_v2_limpia, musgo de noche + luna), 941x1107 y 338x397. Producto = el vape recortado de esa misma escena con fondo transparente (alto 1000 y 480). Cache ?v=2.
- En simple: el Torch se ve en alta calidad, con el mismo paisaje que el video, en vez de la foto de estudio pixelada.
- Pasos: sin cambio.

### [stock] Stock 25/12 — index.html
- Técnico: Ice King Watermelon 5→4, Strawberry 5→4, sin Melon Grape Menthol. Boost Mix y V400 `outOfStock:true, flavors:[]` (vendidos). Dozo: Watermelon Skittlez 3 (Indica), Jolly Rancher 1 (Indica), Rainbow Ropes 1 (Híbrida), Sour Headbandz 1 (Híbrida). Dozo x Torch: sabores corregidos → Star Berry 3 (Híbrida), Rainbow Grapes 2 (Híbrida), Russian Cream 3 (Indica).
- En simple: se vendieron 3 Ice King, el último Boost Mix, el último V400 y 1 Dozo (a $70.000). Los THC ya muestran si son Indica o Híbrida.
- Pasos: sin cambio.

### [precio] EBCREATE a $19.500 (termina el "solo hoy") — index.html
- Técnico: EBCREATE BC PRO price 19500, sin `comboOff` (vuelve el combo normal: 2 x $18.000), cinta '🔥 PROMO' en vez de 'SOLO HOY'. Sigue con $23.500 tachado y como promo arriba en la lista.
- En simple: el EBCREATE sale $19.500, o $18.000 c/u llevando 2.
- Pasos: sin cambio.

### [diseño] Ice King se ve en promo también en la lista — index.html
- Técnico: ELFBAR ICE KING `cartel.listPromo:true` → la tarjeta de abajo muestra $32.000 tachado + -11% y va arriba en la lista, después del EBCREATE. El precio no cambia ($28.500, llevando 2 $27.500).
- En simple: el Ice King aparece como promo en la lista, igual que el EBCREATE.
- Pasos: sin cambio.

### [diseño] El Dozo común pasa a ser el negro, con pantalla violeta noche — index.html, img/productos/(sm/)dozo_solo.webp, img/productos/(sm/)dozo_escena.webp
- Técnico: foto nueva del Dozo negro (foto del dueño en la mano, limpiada con IA en Artlist: sin la mano, fondo transparente) → dozo_solo (480 y 1000 de alto). Escena nueva armada en local: noche violeta con estrellas y reflejo. Theme b1 #1e1430, b2 #0a0612, acc #b38cff. Cache: dozo_escena ?v=3, dozo_solo ?v=2. El blanco queda solo para el Dozo x Torch.
- En simple: el Dozo se ve negro en toda la web y su pantalla es violeta; el Torch sigue blanco y negro.
- Pasos: sin cambio.

### [precio] V400 vuelve a $26.000 (termina la promo) — index.html
- Técnico: IGNITE V400 ICE sin `originalPrice`, `promo`, `promoOrder` ni `comboOff:0` → $26.000 con el combo normal, como antes del 22/12. EBCREATE sigue en promo ($18.000, 2 x $17.000).
- En simple: para el 24/12 quedan en promo el EBCREATE; el V400 (queda 1) vuelve a su precio.
- Pasos: sin cambio.

### [stock] Dozo x Torch con foto y estética blanco y negro · MIBO agotado — index.html, img/productos/(sm/)dozo_torch_escena.webp, img/productos/dozo_torch.webp
- Técnico: el detalle de THC con `theme` usa `scene` de fondo y el Torch no tenía → pantalla vacía. Se armó una escena de estudio en blanco y negro (foco blanco, piso con reflejo) y se agregó la versión grande de la foto. Theme b1 #1c1c1c, b2 #050505, acc #f2f2f2. MIBO 35K: se vendió el último → `outOfStock:true`.
- En simple: el Torch ya muestra su foto y se ve blanco y negro. Quedan 31 vapes + 17 de THC.
- Pasos: sin cambio.

### [stock] Llega el Dozo x Torch (modelo nuevo, $75.000) y restock de Dozo — index.html, img/productos/sm/dozo_torch.webp
- Técnico: nuevo producto THC `dozo_torch` (2,5g, $75.000, sin escena): Blue Cherry Gelato 3, Rainbow Ropes 2, Russian Cream 3. Foto recortada de fotos/dozo x torch.jpg (fondo blanco quitado). Dozo: Sour Headbandz 2, Rainbow Ropes 1, Jolly Rancher 2, Watermelon Skittlez 2 (sigue a $69.000). Los THC no entran en el panel de socios (sin costo cargado).
- En simple: hay un vape de THC nuevo y volvió el Dozo con 4 sabores. Quedan 32 vapes + 17 de THC.
- Pasos: sin cambio.

### [stock] Stock 23/12 tarde: 6 vapes + 1 Phenom vendidos · LUMA 40K agotado — index.html
- Técnico: Ice King 17 (Watermelon 5, Melon Grape Menthol 1). LUMA 40K sin sabores → `outOfStock:true`. EBCREATE 8 (salen Aurora Berries y Watermelon Peach Frost). V400 1. Phenom: sale Green Crack (queda Ice Cream Cake 2). MIBO sigue (1, fuera de casa). Resto igual.
- En simple: quedan 32 vapes + 3 de THC.
- Pasos: sin cambio.

### [stock] Stock 23/12 mañana: 9 vendidos · vuelve el Aurora Berries (no se había vendido) — index.html
- Técnico: Ice King 19 (salen Cranberry Pineapple Juice, Green Apple Ice y Sour Apple Ice; Baja Splash 2). Summer 2. V400 2 (sale Strawberry Watermelon). EBCREATE vuelve Aurora Berries 1 (se había sacado por error anoche). MIBO sigue (1). Resto igual.
- En simple: quedan 39 vapes + 4 de THC.
- Pasos: sin cambio.

### [stock] Stock 22/12 noche: restock de Ice King (+17, 3 sabores nuevos) y 3 Summer · 5 vendidos — index.html
- Técnico: Ice King 25 (entran Strawberry Ice 5, Cranberry Pineapple Juice 2, Melon Grape Menthol 2; Double Apple 4, Baja Splash 4, Watermelon 6). Summer vuelve con Neon Twist 3 (sigue en liquidación). Ventas: LUMA 40K −2 (sale Banana Ice), EBCREATE −2 (sale Aurora Berries, Watermelon Peach Frost 1), Blacksheep 55K −1. MIBO sigue (1). THC y Apple sin cambios.
- En simple: quedan 46 vapes + 4 de THC.
- Pasos: sin cambio.

### [stock] Sale el Elfbar Summer Neon Twist (agotado) — index.html
- Técnico: ELFBAR SUMMER sin sabores → `outOfStock:true`.
- En simple: ya no queda ningún Summer.
- Pasos: sin cambio.

### [stock] Vuelve el MIBO 35K Mango Peach Ice (1) en liquidación a $20.000 — index.html
- Técnico: MIBO 35K sin `outOfStock`, sabor Mango Peach Ice stock 1; `price` $21.000 → $20.000 (tachado $24.000, `clearance`). No se había vendido: se había sacado por error el 18/12.
- En simple: queda 1 MIBO a $20.000 en liquidación.
- Pasos: sin cambio.

### [precios] EBCREATE a $18.000 (2 x $17.000) · V400 pasa de liquidación a promo — index.html
- Técnico: EBCREATE `price:18000` (sigue `comboOff:2000`). V400: sale `clearance`, entra `promo:true` con `comboOff:0` (sin "Llevando 2": con combo + pase del 20% quedaría casi sin ganancia); sigue `promoOrder:2`, primero en la lista.
- En simple: el EBCREATE sale $18.000, o $17.000 c/u llevando 2. El V400 se ve como promo, ya no como liquidación.
- Pasos: sin cambio.

### [precios] EBCREATE llevando 2 a $16.000 c/u · V400 sale de la cartelera y las 2 promos van primeras abajo — index.html
- Técnico: EBCREATE `comboOff:2000` (2 x $16.000) y `cartel.listPromo:true` (en la lista se ve como promo, no "plain"). V400 sin `cartel`, con `promoOrder:2`. `defaultRank`: una liquidación con `promoOrder`, o un producto de la cartelera con `listPromo`, se ordena por `promoOrder` junto a las promos.
- En simple: arriba en grande quedan EBCREATE e Ice King. En el catálogo de abajo, lo primero que se ve son el EBCREATE y el V400 en promo.
- Pasos: sin cambio.

### [precios] Arriba en grande: EBCREATE y V400 (solo hoy) · LUMA y Blacksheep 55K dejan de ser promo — index.html
- Técnico: cartelera `order`: EBCREATE 1, V400 2 (nuevo `cartel`, cinta "⚡ SOLO HOY"), Ice King 3. LUMA 40K y Blacksheep 55K sin `promo`/`promoOrder`/`originalPrice` (mismo precio, sin tachado ni -%). En la tarjeta ancha, lo que está en liquidación no muestra "2 x" (no entra en el combo).
- En simple: arriba se ven primero las promos del día. LUMA y Blacksheep quedan como productos comunes, con el mismo precio.
- Pasos: sin cambio.

### [precios] Promo solo hoy: EBCREATE a $17.000 (sin combo) · V400 en liquidación a $24.500 — index.html
- Técnico: EBCREATE `price:17000`, `comboOff:0` (no suma "Llevando 2"), cinta de la cartelera "🔥 SOLO HOY"; en la tarjeta ancha, sin combo se muestra "🔥 Solo hoy" en lugar de "2 x". V400: `clearance:true`, $26.000 → $24.500 (sin combo ni pase). Se deshizo la prueba de "Llevando 3".
- En simple: hoy el EBCREATE sale $17.000 cada uno y el V400 queda en liquidación.
- Pasos: sin cambio. Para volver: EBCREATE `price:19500` sin `comboOff`, y V400 `price:26000` sin `clearance`.

### [stock] Stock 22/12: 2 vendidos — TE30K agotado y sale Black Mint del EBCREATE — index.html
- Técnico: TE30K sin sabores → `outOfStock:true`; EBCREATE 11 (sale Black Mint). Resto igual. Apple sin cambios.
- En simple: quedan 31 vapes + 4 de THC.
- Pasos: sin cambio.

### [funcional] Panel de socios (economía) en /panel-socios/ — panel-socios/
- Técnico: página aparte con contraseña. Los datos van cifrados (AES-256-GCM, clave PBKDF2-SHA256 600.000 vueltas) en `panel-socios/datos.js`; sin la contraseña no se lee nada. `noindex`. Se genera desde la carpeta local "5 Economía" (`sistema/actualizar.py`), que no se sube.
- En simple: vos y Fran pueden ver la economía desde cualquier celular o compu, con contraseña. Menú ☰ con este mes, cómo crecer y el historial de cada mes.
- Pasos: abrir el link → contraseña (una sola vez por dispositivo).

### [stock] Stock 21/12 noche: recuento (19 vendidos) y salen los sabores agotados — index.html
- Técnico: Ice King 8 (sale Mango Magic), Summer 1, Sweet King 1, TE30K 1 (sale Bubbaloo), LUMA 40K 3 (salen Peach Mango Watermelon y Mango Ice), EBCREATE 12 (sale Sour Fcuking Fab), Boost Mix 1, Blacksheep 2 (sale Aloe Grape), V400 4, Phenom 3, Dozo 1. Apple sin cambios (cargadores = 7, limitados por cables).
- En simple: quedan 33 vapes + 4 de THC.
- Pasos: sin cambio.

### [funcional] Filtros sin recuadros grandes · nuevo orden de "Más vendidos" — index.html
- Técnico: en `productCardHTML`, `wide` (clase `p-card--fav`) solo con `sortMode === null`, así que con "Más pitadas", "Más vendidos" o "Menor precio" el Ice King deja de verse grande. `POPULARITY_ORDER` queda: Boost Mix, Ice King, LUMA 40K, Blacksheep (55K, 40K, Ice 40K), EBCREATE y el resto como estaba.
- En simple: los recuadros grandes aparecen solo en la página sin filtros. Con un filtro, todos se ven del mismo tamaño.
- Pasos: sin cambio.

### [funcional] Ubicación actual: ahora carga también el número de casa · campo Localidad sin cortes — index.html
- Técnico: el botón "Usar mi ubicación actual" consulta en paralelo OpenStreetMap (barrio/localidad) y ArcGIS/Esri `reverseGeocode` con `featureTypes=PointAddress,StreetAddress` (calle + altura, gratis y sin clave). Si Esri trae número, se usan su calle y su altura. El espacio para el chip "Llega hoy" (`padding-right:150px`) solo se reserva con la clase `.has-when`, que pone `paintZoneWhen()`. Placeholder "Ej: Hurlingham".
- En simple: como en WhatsApp, al tocar el botón se completa "Calle 1234" sola. El texto de Localidad ya no se corta.
- Pasos: antes ubicación → había que escribir la altura a mano → ahora 0 pasos (solo piso/depto si hace falta).


### [funcional] Pase de compras de 15 niveles (reemplaza "20% OFF en la 5ta compra") — index.html
- Técnico: nueva config `PASS_LEVELS=15` y `PASS_REWARDS={3:5,6:8,9:10,12:12,15:20}`; `renderLoyalty()` dibuja los 15 niveles en una tira deslizable centrada en el nivel actual (hechos con tilde, bloqueados con candado, premios dorados), barra de avance y mensaje del próximo premio. Al pasar el nivel 15 arranca la temporada siguiente. El mensaje de WhatsApp (`clientOrderLine`) suma "compra N° X (nivel Y del pase): le toca Z% OFF".
- En simple: el cliente ve todos los premios desde el primer día y siempre sabe cuánto le falta ("Te faltan 2 compras para 8% OFF"). Para cambiar premios se editan 2 líneas.
- Pasos: antes ver el premio = 1 barra con un solo premio a 5 compras → ahora 0 clics para ver los 5 premios y el próximo.

### [funcional] Perfil: pase arriba y "Mis datos" desplegable — index.html
- Técnico: vista `#acctMeView` reordenada: foto+nombre en fila, pase (`.pass`) como bloque principal, y teléfono/dirección dentro de `<details id="acctData">` cerrado por defecto. Botones de cerrar sesión / borrar cuenta intactos.
- En simple: al abrir "Mi cuenta" lo primero que se ve es el pase y el premio que viene; los datos están a un toque.
- Pasos: antes el pase quedaba debajo de la foto y el nombre (hay que bajar) → ahora visible sin scroll.

### [funcional] Botón "Ingresar a mi cuenta" más liviano (vidrio) — index.html
- Técnico: `.acct-strip` pasa de gradiente azul sólido a fondo casi transparente con borde fino claro; flecha y avatar también en vidrio; borde giratorio más tenue; foco visible.
- En simple: ya no se confunde con los botones azules de compra; se ve como una opción secundaria.
- Pasos: sin cambios (1 → 1).

### [estética] Perfil como "tarjeta de jugador" — index.html
- Técnico: `.acct-me-head` con avatar más grande (74px), aro conic-gradient azul→dorado que gira (`::before` + máscara radial, usa `--spin`), luz radial detrás y saludo en Bungee con degradé (2 líneas máx., tamaño con `clamp` para nombres largos). Entrada suave `pxRise`. Tokens del perfil/pase en `.acct-card` (`--px-*`: colores, alturas, tiempos).
- En simple: al entrar a tu perfil lo primero que ves es tu foto con un aro brillante y tu nombre bien grande, como en un juego.

### [estética] Pase de compras estilo "pase de batalla" — index.html
- Técnico: con 8 niveles la tira deja de deslizarse: grilla de 4 columnas × 2 filas (`grid-auto-flow:column`); arriba la compra común (chip chico), abajo la compra con premio (tile alto dorado) unidas por un tramo que se enciende al completarse. El % OFF va grande en Bungee con degradé dorado (markup `<b>10%</b>OFF` en el template de `renderLoyalty`, sin tocar la lógica). Premio final (`:last-child`): trofeo, aro de fuego que gira, chip "FINAL". "Próxima" respira (`pxBreathe` / `pxBreatheGold`), destello que cruza los premios (`pxShine`) y el cupón del próximo premio (`pxSweep`). Barra de XP segmentada en `--px-levels` casilleros con chispa en la punta. `html.lite` y `prefers-reduced-motion` apagan todo lo que se repite. Textos fijos "15" y "deslizá" adaptados.
- En simple: ves los 8 niveles y los 4 descuentos juntos de un vistazo, sin deslizar; lo que ya compraste queda encendido en azul, lo que viene brilla en dorado y el 25% final es un trofeo con fuego.
- Ojo: la grilla asume premio cada 2 compras; si se cambia ese patrón hay que revisar el diseño.

### [estética] Botón "Ingresar a mi cuenta" como cápsula de vidrio — index.html
- Técnico: `.acct-strip` pasa a píldora (`border-radius:999px`) con vidrio escarchado claro (degradé blanco 17%→6%, `backdrop-filter` blur+saturate), borde superior más luminoso, avatar redondo, flecha sin caja. Se reemplaza el borde giratorio (el mismo de las tarjetas en oferta) por un destello que cruza cada 7 s (`stripSheen`). Lite: sin blur ni destello. Tokens `--strip-*` en el propio bloque.
- En simple: deja de parecer una caja/botón como los de abajo; es una cápsula clarita y transparente, como un pase de acceso flotando.

### [funcional] Cambiar la dirección de envío desde "Mis datos" — index.html
- Técnico: `renderDataRows()` muestra teléfono + dirección con botón "Cambiar" (o "Agregar" si no hay). Edita en el lugar (localidad + calle) y "Guardar" actualiza el perfil local (el checkout ya lo lee con `prefillDeliveryFromProfile`) y manda la acción `cambio` que ya existía en `scripts/registro-clientes.gs` (planilla). Sin dirección: "Sin dirección guardada. Se guarda sola cuando hagas tu primer envío." Al abrir "Mis datos" o el editor, el card se desplaza lo justo para ver "Borrar mi cuenta" (`keepActionsVisible`).
- En simple: un cliente que ya compró puede corregir a dónde le llevamos el pedido sin esperar al próximo envío.
- Pasos: antes imposible (sin edición) → ahora 4 toques (Mis datos, Cambiar, escribir, Guardar).

### [funcional] El botón de cuenta vende el premio (texto armado desde PASS_REWARDS) — index.html
- Técnico: `perkParts()` arma "Cada 2 compras ganás hasta 25% OFF" leyendo PASS_REWARDS (si los premios no son parejos: "Sumá compras y ganás hasta X% OFF"). Se usa en el subtítulo animado del botón y en una línea `.acct-perk` en las vistas de ingresar y crear cuenta.
- En simple: antes decía algo vago; ahora dice el premio concreto y cambia solo si se cambian los premios.
- Pasos: sin cambios (lectura de un vistazo).

### [funcional] Sin sesión se abre primero "Crear cuenta" — index.html
- Técnico: `userBtn` abre `registro`, salvo que `hadAccountBefore()` (marquita `vapesoon_hubo_cuenta` en localStorage, puesta en `saveClientProfile`, o cuentas en `vapesoon_cuentas`) sea verdadero: ahí abre `ingreso`. Se agregó "¿Ya tenés cuenta? Ingresar" (`#acctToLogin`) en el registro y el título del botón es "Creá tu cuenta" para nuevos, "Ingresar a mi cuenta" para quienes ya tuvieron una.
- En simple: el cliente nuevo ve directo el formulario de crear cuenta; el que ya tuvo una ve ingresar.
- Pasos: cliente nuevo antes 3 (abrir, tocar "Crear cuenta", llenar) → 2 (abrir, llenar).

### [estética] Pase: el camino se lee en orden (1 → 8) — index.html
- Técnico: la grilla pasa de "columnas" (1/3/5/7 arriba, premios abajo) a dos renglones en orden de lectura (1-2-3-4 / 5-6-7-8) con `grid-template-columns: repeat(2, común angosta, premio ancho)` (tokens `--px-step-fr` / `--px-reward-fr`). Entre nivel y nivel, flechita de camino (`::before` con `clip-path`) que se enciende en azul al completar el anterior; el renglón 1 "sale" por la derecha y el 2 "entra" por la izquierda. Candados de premio: insignia dorada de 20px con borde oscuro; candados comunes en celeste. Sin scroll horizontal a 360px.
- En simple: ahora el pase se lee como un texto, de izquierda a derecha y de arriba a abajo, con flechitas que marcan el camino; los premios dorados siguen siendo los más grandes y los candados se ven bien.
- Nota: la línea de estado ya decía "Te faltan N compras para X% OFF" cuando falta más de 1 compra; no hizo falta tocar el texto.

### [estética] Botón "Ingresar a mi cuenta": credencial de vidrio oscuro — index.html
- Técnico: `.acct-strip` vuelve a esquinas chicas (`--strip-radius:12px`, pedido del dueño), vidrio ahumado oscuro y muy transparente (`rgba(2,10,26,.42→.18)` + blur), borde fino, línea de luz celeste a la izquierda (`::before`, `--strip-accent`) y destello tenue. Lite: sin blur. Reemplaza la cápsula clarita de la ronda 1.
- En simple: el botón ahora es más cuadrado, más oscuro y se ve el fondo a través; la rayita de luz a la izquierda lo hace distinto de los botones azules de abajo.

### [funcional] Cartel de crear cuenta / ingresar con una sola línea de texto — index.html
- Técnico: se sacó el párrafo `.acct-perk` y los textos "Entrá con tu WhatsApp, sin contraseña" / "Promos y envíos que se completan solos"; la línea animada bajo el título (`.tw[data-perk]`) ahora muestra solo el premio, armado desde PASS_REWARDS.
- En simple: el cartel tiene el título y una sola frase que vende ("Cada 2 compras ganás hasta 25% OFF"), sin repetir cosas.
- Pasos: sin cambios (menos lectura: 2 frases → 1).

### [estética] Cartel de cuenta: entrada suave y el primer campo "te llama" — index.html
- Técnico: `.acct-card` entra con un rebote mínimo (sube 12px desde `scale(.975)`, curva `cubic-bezier(.3,1.22,.5,1)` en .42s) en vez de `--ease-spring`, que se pasaba de más. El primer campo (`#acctName` en crear cuenta, `#acctLoginPhoneBox` en ingresar) late 2 veces con el borde encendido (`acctFieldCall`, arranca a .4s, solo mientras `.acct-overlay.open`) y queda quieto. `html.lite` y `prefers-reduced-motion`: sin rebote ni latido, solo el brillo del borde una vez (`acctFieldGlow`). Tokens `--acct-pop-*` / `--acct-call-*` en `.acct-card`.
- En simple: el cartel aparece con un saltito apenas perceptible y la cajita del nombre (o del WhatsApp al ingresar) se ilumina un segundo para que sepas dónde escribir.

### [funcional] "Mis datos" completo: nombre editable, compras y ayuda — index.html, scripts/registro-clientes.gs
- Técnico: `renderDataRows()` ahora arma 5 filas (la de compras se oculta con 0 compras) con ícono: Nombre (Cambiar → input → Guardar), WhatsApp (solo lectura, "Es tu forma de entrar"), Dirección (como estaba), Mis compras (total + "Última: 22 nov" si hay fecha local) y "¿Necesitás ayuda? Escribinos" (link a WhatsApp de la tienda con `WHATSAPP_NUMBER`). No se inventó contraseña. El nombre se guarda en el perfil y se manda a la planilla con 'cambio'; en `registro-clientes.gs` la acción 'cambio' ahora también actualiza la columna Nombre.
- En simple: el cliente puede corregir su nombre y dirección, ver cuánto compró y pedir ayuda por WhatsApp, todo en un solo lugar.
- Pasos: cambiar nombre antes imposible → 4 toques; pedir ayuda 3+ → 2 (Mis datos, Escribinos).
- IMPORTANTE: el dueño tiene que volver a implementar el Apps Script (pegar el .gs nuevo y "Nueva implementación") para que el cambio de nombre llegue a la planilla.

### [estética] Ronda 3: "Pase" → "Tus descuentos", simple y oscuro — index.html
- Técnico: se reemplaza el bloque `.pass` (temporada, nivel X de 8, barra XP, grilla de 8 casilleros, trofeo, brillos) por `.disc` (`id="loyal"` y `id="loyalMsg"`/`id="passTrack"` se conservan). Markup: título "Tus descuentos", fila explicativa con 3 íconos SVG animados en secuencia (carrito salta → flecha avanza → etiqueta aparece; ciclo `--dc-loop` 4.2s) "Cada 2 compras → descuento" (el número sale de PASS_REWARDS), una frase de estado y 4 etiquetas `10%·15%·20%·25% OFF` con un puntito por compra arriba; la próxima en dorado ("próximo"), las usadas apagadas ("✓ usado"). `renderLoyalty` solo cambió su markup y textos: "Tu próxima compra tiene X% OFF" / "Te falta(n) N compra(s) para tu X% OFF" (N = compras antes de la que trae el descuento). Sin "temporada", "nivel", "final" ni emojis. Perfil: avatar 56px a la izquierda del nombre, sin aro giratorio, nombre en Poppins. Tarjeta del perfil casi negra (`.acct-card:has(#acctMeView:not(.hidden))`, login/registro no cambian). Tokens `--dc-*`. html.lite y reduced-motion: íconos quietos.
- En simple: el perfil ahora dice en una línea cuánto te falta y para qué descuento, y debajo ves los 4 descuentos con el próximo resaltado. Nada de juegos ni trofeos: se entiende en 2 segundos.

### [estética] Botón de cuenta: más transparente y con una lucecita que recorre el borde — index.html
- Técnico: `.acct-strip` con vidrio oscuro más transparente (`rgba(2,10,26,.26→.08)`, blur 4px), sin la línea LED izquierda ni el destello. Nueva `::after`: conic-gradient con un arco chico de luz (`--strip-light`) enmascarado al borde, una vuelta cada `--strip-light-lap` (9s). Se apaga en html.lite y reduced-motion (reglas existentes sobre `::after`).
- En simple: el botón deja ver más el fondo, y una luz chiquita da la vuelta al borde muy despacio.

### [estética] Ronda extra: "Tus descuentos" con un solo punto focal, paleta azul — index.html
- Técnico: orden del ojo 1) mensaje clave "2 compras → descuento" (16px, íconos SVG de trazo 2px y 20px, en secuencia: carrito salta, flecha avanza, etiqueta aparece), 2) fila de 4 etiquetas (grilla de columnas iguales; ticks de compra a la misma altura; la próxima es la única con relleno, celeste del sitio `#6fb6ff→#3d8de0`, más alta y latiendo con `discCall`; las ya ganadas apagadas; las no alcanzables más angostas, al 50% y con una X fina de 1px hecha con `::before/::after`), 3) detalle chico de 12.5px debajo ("Tu próxima compra tiene X% OFF" / "Te falta N compra para tu X% OFF"). Se sacó el título, las leyendas "próximo/usado" y todo el dorado. Tarjeta del perfil más transparente (fondo al 80-88% + blur 10px; en lite sin blur y más opaca). Tokens `--dc-*` (acento, tamaños de etiqueta/tick, largo de la X). html.lite y reduced-motion: nada se mueve.
- En simple: el ojo va directo a "2 compras → descuento" y después a la etiqueta celeste que late (tu próximo descuento); lo demás queda apagado. Las compras hechas tienen tilde y los descuentos que todavía no podés tener se ven tachados.

### [estética] Recuadro de Instagram del footer: 10% OFF + 3 pasos con íconos — index.html
- Técnico: `a.footer-promo` pierde la pastilla "Beneficio" y el párrafo. Queda: título "10% OFF" (Bungee 32-40px, degradé blanco→celeste→neón, el foco) + "en tu próxima compra", mascota a la derecha (78px), fila `.fp-steps` de 3 pasos con SVG de trazo 2px en círculos de 44px (cámara "Subí una historia" → @ "Etiquetá @vapesoon.arg" → etiqueta "Tu 10% OFF") que se encienden en orden (`fpLight`/`fpNudge`/`fpPrize`, ciclo `--fp-loop` 4.2s), y "Ir a Instagram" como barra-botón a todo el ancho. Sin naranja ni amarillo (antes `--grad-hot`). Tokens `--fp-*` en `.footer-promo`. html.lite y reduced-motion: íconos quietos.
- En simple: el recuadro se entiende mirando los dibujitos: subí una historia, etiquetanos y tenés 10% OFF. Pasó de 15% a 10%.

### [estética] "Tus descuentos": etiquetas bloqueadas más legibles y frase que se escribe sola — index.html
- Técnico: etiquetas secundarias más grandes (`--dc-chip-w` 92%, `--dc-chip-h` 44px, `--dc-off-small` 15px; la próxima sigue siendo la única llena y más alta). La frase de estado se arma como tramos [texto, negrita] y `typeDiscMsg()` la escribe letra por letra (30 ms, arranca a .65s) sobre un fantasma invisible que reserva el lugar (no salta ni queda cortada); lectores de pantalla reciben la frase entera (`.sr-only`). html.lite y reduced-motion: frase completa directa.
- En simple: los descuentos tachados se leen mejor y la frase "Te falta 1 compra para tu 10% OFF" aparece escribiéndose, como el botón de la cuenta.

### [estética] Tarjetas de cuenta unificadas, carrito de vidrio oscuro y promo del carrito en una línea — index.html
- Técnico: `.acct-card` (ingresar, crear cuenta y perfil) usa el mismo `--dc-bg` (azul casi negro al 66-78% + blur 10px; en lite sin blur y más opaco); antes solo el perfil, ahora más transparente. Carrito flotante `.cart-bar` (y expandido): vidrio oscuro `rgba(4,14,32,.42)` + blur, borde celeste fino, sin la esfera azul; badge igual. Lite: oscuro opaco sin blur. Promo del carrito `.cart-combo-nudge`: misma paleta/borde/ícono/flecha, pero el texto queda en UNA línea ("+1 vape y ahorrás **$3.000**"), más grande y pesado (14-16.5px, 700) con el monto un 10% más grande; se oculta el tag "Promoción" (template: solo esa línea). Ajuste de la etiqueta "Bienvenida" (agregada por funcional) para que entren 5 columnas a 360px (texto 8px, gap 6px).
- En simple: las tres tarjetas de la cuenta ahora tienen el mismo color oscuro transparente; el carrito de abajo es de vidrio oscuro; y la promo del carrito se lee de un tirón en una línea.

### [funcional] Iniciar sesión / crear cuenta ya no abre el perfil — index.html
- Técnico: `finishAuth()` cierra el cartel y deja la portada; el aviso de éxito es el botón de cuenta (nombre/foto + frase nueva, con un saltito `.just-in`). Con cuenta nueva el confeti ahora cae sobre el botón (contenedor fijo temporal) en vez de dentro del cartel.
- En simple: al entrar o registrarte volvés directo a la tienda, sin pasar por otra pantalla.
- Pasos: registrarse antes 3 pantallas (formulario, perfil, cerrar) → 2 (formulario, tienda).

### [funcional] Texto legal del carrito en una línea — index.html
- Técnico: "El envío no está incluido. Confirmamos total y stock por WhatsApp." (era un párrafo de 3 líneas). Es el único lugar donde aparecía ese texto.
- En simple: se lee de un vistazo.
- Pasos: sin cambios.

### [funcional] Descuento de bienvenida 10% (WELCOME_OFF) y botón de portada con sesión — index.html
- Técnico: `const WELCOME_OFF = 10` junto a PASS_REWARDS. La 1ª compra (orders = 0) tiene ese % una sola vez. `discountInfo()` arma la misma frase para "Tus descuentos" y el botón de portada (con sesión dice "Tu primera compra tiene 10% OFF de bienvenida" / "Te falta 1 compra para tu 15% OFF" / "Tu próxima compra tiene X% OFF", escrita, queda ~11 s, se desvanece y se reescribe; sin tipeo en lite/reducir movimiento). Etiqueta `.disc-welcome` ("Bienvenida 10%") antes de las del pase. Sin cuenta: "Creá tu cuenta y llevate 10% OFF" en el botón y en el cartel de registro. WhatsApp: "🎁 Primera compra con cuenta: le toca 10% OFF de bienvenida" en la compra N° 1.
- En simple: el cliente nuevo ve desde el primer momento que su primera compra sale con 10% menos.
- Pasos: sin cambios (más claro de un vistazo).

### [funcional] Los descuentos de la cuenta se ven y se aplican en el carrito — index.html
- Técnico: `profileDiscount(items, profile)` calcula el % de la próxima compra (bienvenida o nivel del pase, compra N° orders+1) sobre los vapes a precio normal (los de `cartVapeCount`) después de restar el combo, redondeado a $100 hacia abajo. Fila "🎁 Tu descuento 15% OFF −$X" (o "Bienvenida 10% OFF") bajo la del combo; `cartTotal()` (barra del carrito), el total del carrito y el mensaje de WhatsApp ("Descuento cuenta 15%: -$X") usan el mismo cálculo. Sin sesión: línea chica "Creá tu cuenta y llevate 10% OFF" que abre el registro; con sesión y sin premio en esa compra: "Con esta compra, la próxima tiene 15% OFF".
- En simple: lo que el cliente ve en el perfil como descuento ahora se descuenta de verdad en el total que le llega por WhatsApp.
- Pasos: sin cambios (el descuento es automático).

### [estética] Bienvenida fuera de la fila de descuentos — index.html
- Técnico: se saca la 5ª etiqueta "Bienvenida 10%" de `#passTrack` (volvía a haber dos "10%" seguidos y el texto de 8px no se leía); la fila vuelve a 10/15/20/25 con los tamaños de antes. Con 0 compras, `#loyalMsg` recibe `.is-welcome` y se muestra como cupón celeste con ícono de regalo SVG (máscara CSS), 13.5px, arriba de la fila (flex `order`), latiendo como la próxima; las 4 etiquetas quedan neutras (sin X ni resaltado). Con 1+ compras no se muestra nada de bienvenida. La frase sale de `discountInfo` sin cambios. Lite/reduced-motion: cupón quieto.
- En simple: si nunca compraste, lo primero que ves es un cupón "Tu primera compra tiene 10% OFF de bienvenida"; después, la fila de siempre con 10/15/20/25.
- Ajuste: la frase de bienvenida se acortó a "Tu 1ª compra tiene X% OFF" (X = `WELCOME_OFF`, hoy 5%) para que entre en 1 línea en el botón de portada a 360px; el cupón del perfil suma arriba la palabra "BIENVENIDA" (CSS `::after`, 11px) y el ícono de regalo, en grilla de 2 filas.

### [estética] TE30K "helado": halo que respira y gotitas — index.html
- Técnico: flag nuevo `icy:true` en CATALOG (TE30K) → clase `.p-card--icy` en `productCardHTML` + capa `<span class="p-frost">` con 5 gotitas (`<i>`, gradiente radial tipo perla) que se condensan y resbalan (9s) y 2 destellos de 4 puntas (`<b>`, clip-path) que titilan. Halo exterior + escarcha interna con `box-shadow` animado (`icyBreath`, 6.5s, pico 18px), más lento y suave que el pulso del V400 (2.6s), que sigue siendo el que más resalta. Borde giratorio en blanco-hielo. Tokens `--icy-*` en un solo bloque al final del `<style>`. Lite y reduced-motion: halo fijo, gotas quietas, sin destellos. Reutilizable: cualquier producto con `icy:true`.
- En simple: la tarjeta del TE30K parece recién salida del freezer: un brillo celeste que respira despacio y gotitas de agua que aparecen y se escurren sobre la foto. El V400 sigue siendo la estrella.

### [estética] Foto nueva del TE30K (azul con gotitas) — img/productos/elfbar_te30k.webp
- Técnico: recorte del vape de la derecha de `fotos/elfbar te30k.webp` con cv2.grabCut + máscara rellenada; la esquina inferior izquierda (tapada por un arándano) se reconstruyó copiando la franja inferior del mismo cuerpo, y la boquilla con umbral propio para conservar el filo de luz. Exportado a 1000px y 480px de alto (webp con transparencia), `?v=3` en `__PRODUCT_PHOTOS__`. Se mantiene `photoScale:0.85`. Fotos anteriores respaldadas fuera del proyecto.
- En simple: el TE30K ahora se ve azul, con gotitas, igual que la publicidad que te gustó, y combina con el brillo helado.

### [stock] Cotización S12923: 89 vapes en reserva (llegan el lunes 14/12) — index.html
- Técnico: `preorder:true` + sabores/stock en EBCREATE BC PRO (28), IGNITE V500 (5), IGNITE V400 ICE (6), BLACKSHEEP 55K (13), IGNITE VMIX (14, con nota "2 sabores en 1") y modelo nuevo LUMA 40K (23, $27.000, foto `dinner_lady_luma`). `PREORDER_ETA = 'el lunes 14/12'`. HOME_ORDER: los nuevos van después de Ice King, TE30K y Summer.
- En simple: lo que llega mañana ya se puede reservar desde la página. Cuando llegue, se saca `preorder:true` y queda como stock normal.

### [stock] S12923 a venta normal, VMIX → Boost Mix y fotos del detalle parejas — index.html
- Técnico: se saca `preorder:true` de los 6 modelos (`PREORDER_ETA` vuelve a 'la semana que viene'). Los sabores "IGNITE VMIX 40K NEW" de la cotización son el IGNITE BOOST MIX: pasan a ese modelo (14) y el VMIX vuelve a agotado; HOME_ORDER usa BOOST MIX en su lugar. V400 sin "Icy" en los sabores. `modalScale` (solo foto del detalle): Blacksheep 55K 1.4, EBCREATE 1.15, V400 1.12, V500 0.8, LUMA 40K 0.78.
- En simple: lo de la cotización ya se compra como cualquier vape, el Boost Mix tiene sus sabores y en el detalle todas las fotos se ven del mismo tamaño.

### [funcional] Emojis en todos los sabores (menta 🌿, el hielo no es filtro) y vape siempre por encima de los puffs — index.html
- Técnico: 🌿 entra en FRUIT_EMOJIS, FRUIT_WORDS (mint/menthol/wintergreen) y FRUITS (filtro "Menta"); los sabores de menta del CATALOG cambian ❄️ por 🌿 (el ❄️ sigue solo como agregado de "Ice/Frost", nunca filtro). Arreglo: "pineapple" ya no suma 🍎. Boost Mix con los emojis de cada mitad al lado de su mitad. `.p-glyph{z-index:2}`: el hover con transform armaba una capa en 0 y el vape pasaba por debajo del cartel de puffs (prueba con mouse: antes 8/8 tarjetas mal, ahora 0/8).
- En simple: ningún sabor queda sin emoji, las mentas tienen 🌿 y se pueden filtrar, y el vape nunca más se mete por debajo del "40K PUFFS".

### [precios] Promos nuevas: LUMA 40K y EBCREATE primeras; precios según costo S12923 — index.html
- Técnico: LUMA 40K $24.900 (tachado $27.000) y EBCREATE $19.900 (tachado $23.500) con `promo:true`, primeras en HOME_ORDER. V500 sin promo a $30.000; Boost Mix $28.000; Blacksheep 55K $29.000 (así ninguno pierde con combo + pase 20%). Summer y TE30K sin promo (mismo precio, sin tachado; el TE30K sigue `icy`).
- En simple: arriba de todo están las 2 ofertas nuevas, y los precios del resto quedan para no perder plata aunque el cliente use todos los descuentos.

### [precios] Precios parejos para todo el stock (nunca perder con combo + pase 20%) — index.html
- Técnico: regla precio ≥ costo/0,8 + combo por vape, terminados en .900. Elfbar 40K (Ice King promo, Summer, Sweet King) $28.900 (Ice King 2 × $27.900); V400 Ice $27.900; Boost Mix $28.900; V500 y Blacksheep 55K $29.900; TE30K y Mibo $23.900; promos LUMA 40K $24.900 y EBCREATE $19.900 sin cambios. Ganancia si se vende todo: ~$1.030.000.
- En simple: todos los vapes dejan ganancia aunque el cliente use el combo y el 20% del pase, y los del mismo tipo cuestan lo mismo.

### [precios] Precios redondos (terminados en 000 o 500, por el pago en efectivo) — index.html
- Técnico: Ice King/Summer/Sweet King $28.500 (Ice King 2 × $27.500), V400 $27.500, Boost Mix $28.500, V500 y Blacksheep 55K $30.000, TE30K y Mibo $24.000, promos LUMA 40K $24.500 y EBCREATE $19.500. Ninguno pierde con combo + pase 20% (Ice King queda justo en $0).
- En simple: todos los precios se pueden pagar en efectivo sin vueltos raros.

### [estética] Foto nueva del V400 Ice, brillo helado en las promos e Ice King primero — index.html, img/productos/v400.webp
- Técnico: foto de `fotos/ignite-ice.png` recortada solo al vape (sin el logo de otra tienda del original), fondo quitado (flood fill desde los bordes + contorno relleno), exportada a 1000px y 480px de alto con el mismo aire que la anterior; `?v=4`, `photoScale` 0.92 y `modalScale` 0.95 para que quede parejo con V500 y Boost Mix. El halo helado (`.p-card--icy`) ahora sale solo en todo vape con `promo:true` (no Apple); el TE30K pierde `icy` y queda normal. HOME_ORDER: Ice King primero (tarjeta ancha arriba de todo), después LUMA 40K y EBCREATE.
- En simple: el V400 tiene foto nueva plateada, las ofertas brillan como hielo y el Ice King vuelve a estar arriba de todo.

### [precios/orden] Boost Mix en promo (sin combo), LUMA 40K a precio normal, promos sin burbujitas y catálogo por cantidad de sabores — index.html
- Técnico: Boost Mix $26.000 (tachado $28.500, -9%) con `comboOff:0` (con combo perdería: costo $20.750); el detalle oculta "Llevando 2" si el combo del modelo es 0 y el aviso del carrito no dice "ahorrá $0". LUMA 40K $27.000 sin promo. `.p-frost` (gotitas/destellos) solo con `icy:true`: las promos quedan con el halo. Se elimina HOME_ORDER: orden por defecto = `popular` (Ice King) primero, después más sabores con stock (`availFlavors`), empate por unidades, liquidación al final.
- En simple: arriba el Ice King y después los vapes con más sabores; las ofertas brillan sin burbujas; el Boost Mix pasa a estar en oferta y la LUMA vuelve a su precio.

### [precios/orden] Promos primero (Ice King → Boost Mix → EBCREATE), después por sabores; Boost Mix $27.000 y LUMA 40K $26.000 — index.html
- Técnico: `defaultRank` = promo → `promoOrder` (Ice King 1, Boost Mix 2, EBCREATE 3), resto 100 ordenado por `availFlavors`/`availUnits`, liquidación 1000. Boost Mix $27.000 (tachado $28.500, -5%) con combo propio `comboOff:1000` (2 × $26.500; peor caso +$450). LUMA 40K $26.000 sin promo (peor caso +$1.340).
- En simple: arriba de todo las 3 ofertas en ese orden, y debajo los vapes de más sabores a menos.

### [funcional] Todas las localidades del Conurbano y Gran La Plata, y el envío nunca se traba — index.html
- Técnico: `LOCALITY_PARENT_LIST` suma ~200 localidades (Ramos Mejía, Castelar, Caseros, Olivos, Banfield, Adrogué, City Bell...) colgadas de un nombre de DELIVERY_ZONES; heredan región, costo (`shippingPrice`) y "en el día" (`isSameDayLocality`) de su partido. La lista muestra el partido chiquito abajo y se puede buscar por partido ("matanza"). Si lo escrito no está en la lista aparece "📍 Usar “X”" (envío a coordinar), y si confirma sin tocar ninguna opción se usa lo escrito. WhatsApp: "Localidad: Ramos Mejía, La Matanza (...)".
- En simple: cualquier persona encuentra su barrio, ve cuánto le sale el envío, y si su localidad no está igual puede mandar el pedido.
- Pasos: antes, localidad fuera de la lista = pedido trabado → ahora siempre se puede seguir.

### [estética] Paleta "solo azules" — index.html
- Técnico: capa `html.tema-azul` (al final del `<style>`, siempre activa; `?tema=viejo` muestra la anterior): `--grad-hot` hielo para las etiquetas % OFF (letra azul oscuro), "Más pedido" (`--fav-*`) en azul/celeste/blanco, `--gold`/`--orange-pulp` pasan a celestes, `--ink-dim` más claro, fondo con menos saturación. `stockDotColor` blanco/celeste/azul y sin 🔥 en la etiqueta de oferta ni en "Llevando 2" (`TEMA_AZUL`). Quedan verde (WhatsApp/THC/en el día) y rojo (errores).
- En simple: la página es toda azul galaxia; las ofertas se destacan con brillo de hielo en vez de naranja, y se lee mejor.

### [estética] Intro: barrita de carga más corta y animada — index.html
- Técnico: `.intro-bar span` llena en 1,1 s desde .45 s (antes 1,6 s desde .55 s); `INTRO_HOLD_MS` 2300 → 1800. Chispa en la punta (`.intro-bar::after`, `introSpark`), brillo que la recorre (`span::after`, `introShine`) y pulso de luz al llenarse (`introBarDone`). La barra pasa a `overflow:visible` para que la chispa brille afuera de la línea de 2px. Con movimiento reducido no hay chispa ni brillo.
- En simple: la intro termina medio segundo antes y la línea de carga tiene vida: una chispita la va llenando y al final da un destello.

### [estética] Ficha del producto casi negra y frutas transparentes — index.html
- Técnico: `html.tema-azul #modalOverlay/#modalSheet` con fondo casi negro (#040c1a → #01050c), marco de la foto y filas de sabor más transparentes; `.ff-chip` sin elegir en vidrio oscuro (rgba(120,170,255,.05)) y sin escalón. La ficha del THC conserva su fondo verde.
- En simple: al entrar a un vape el fondo es oscuro como la página, y los botones de frutas no tapan tanto.

### [estética] Filtros en "vidrio oscuro" (F1) — index.html
- Técnico: `html.tema-azul .catalog-filters .filter-chip`, `#filterThcBtn` y `.fruit-filter .ff-chip`: fondo casi transparente (rgba(120,180,255,.07) → rgba(4,14,32,.35)), `backdrop-filter:blur(10px)`, borde fino y brillo arriba, sin el escalón 3D. Elegido: azul translúcido con borde de hielo. En `html.lite` sin difuminado (fondo oscuro fijo).
- En simple: los botones de filtro ya no son bloques azules; son vidrio oscuro que deja ver el fondo, y el que está elegido brilla en azul.

### [estética] Carrito, envío/pago y THC también casi negros — index.html
- Técnico: el fondo oscuro de `#modalSheet` se extiende a `#cartSheet`, `#fulfillSheet`, `#thcSheet` (y sus overlays). Productos THC (`#modalSheet.is-thc`, `.thc-pop-card`): su color propio mezclado al ~40% con casi negro (`color-mix`, con respaldo oscuro fijo). Línea "Combo 2 vapes" del carrito en celeste hielo y con 🎁 en vez de 🔥 (`TEMA_AZUL`).
- En simple: todo lo que se abre arriba de la página es oscuro como ella; los THC siguen con su tono verde/rojizo pero mucho más oscuro, y el carrito ya no tiene naranja.

### [stock] Boost Mix: salen 3 sabores vendidos — index.html
- Técnico: CATALOG → IGNITE BOOST MIX sin Banana Cherry + Grape Ice, Pineapple + Coconut y Triple Berry Ice + Grape Ice (1 c/u). Quedan 4 sabores, 11 unidades; total S12923 en la página: 86.
- En simple: esos tres sabores ya no aparecen para comprar.

### [fotos] Segunda foto (foto real) en IGNITE V500 y LUMA 40K — index.html, img/reales/
- Técnico: `img/reales/v500.webp` y `img/reales/luma_40k.webp` (900×1200) + `img/reales/sm/` (400×533), recortadas a 3:4 desde `fotos productos/`; claves nuevas en `__REAL_PHOTOS__` y `realPhoto` en los dos modelos del CATALOG.
- En simple: igual que el resto, al pasar el dedo/mouse por la tarjeta o con la flechita del detalle se ve la caja en la mano.

### [stock] Recuento 14/12 — index.html
- Técnico: Ice King Melon Grape Menthol 2→1 y Strawberry Ice 4→2 (26 u.); Summer Neon Twist 2→3; Phenom Green Crack 3→2. Sweet King, TE30K, Mibo, Dozo y Apple sin cambios.
- En simple: la página muestra lo que hay en casa después del recuento.

### [contenido] Phenom: modo de uso propio en "Info del producto" — index.html
- Técnico: `THC_PRODUCTS` → Phenom con `usage:[[título, texto]…]` (encendido/apagado con 5 toques, precalentamiento con 2 toques, inhalación de 3 a 5 s). `openThcInfo` lo usa en vez de los 3 pasos generales (los demás THC siguen igual). Pasos: título en el color del producto (`.thc-use-t`), negrita en línea y sin el "•" encima del número.
- En simple: al tocar "Info del producto" en el Phenom se ve cómo prenderlo, precalentarlo y pitarlo bien.

### [estética] Foto nueva del V400 Ice (celeste, ya no gris) — img/productos
- Técnico: recorte de `fotos/ignite v400.webp` (solo el vape, sin la caja ni el fondo blanco), sin el texto "Strawberry Kiwi" impreso (sabor que no hay). 445×1000 y 214×480, `?v=5`; `modalScale` .95 → 1.1.
- En simple: el V400 se ve celeste como el real, y en la ficha un poco más grande.

### [contenido] Phenom: "Modo automático" y "Consejo amable" — index.html
- Técnico: `usage` del Phenom: el paso 2 se titula "Modo automático" (antes "Precalentamiento (pre-heat)"); el paso 3 pasa a "Consejo amable: caladas de no más de 3 a 5 segundos para no sobrecalentar la resistencia" (antes "Inhalación").
- En simple: los pasos dicen lo que pidió el dueño.

### [estética] Foto nueva del LUMA 40K (rojo, Cherry Ice) — img/productos, index.html
- Técnico: recorte de `fotos/luma 40k 1.webp` (solo el vape, sin fondo blanco ni cartel naranja), agrandado ×4 con Real-ESRGAN local y letras "CHERRY ICE" rehechas. 432×1400 y 197×640, `?v=4`. En ≥820px `.modal-media` pasa a `align-self:flex-start; position:sticky; top:30px`.
- En simple: el LUMA se ve rojo y más nítido; en la compu la foto del detalle queda arriba y acompaña al bajar por los sabores (antes caía abajo en los vapes con muchos sabores).

### [stock] Recuento 16/12 — index.html
- Técnico: bajan Ice King (Cherry Fuse 1, Sour Apple Ice 2, Strawberry Ice 1), EBCREATE (Strawberry Raspberry Frost 1) y Boost Mix (Strawberry Grape + Kiwi Watermelon 1, Watermelon + Grape 1). Salen: TE30K Peach Mango Watermelon; LUMA Blue Mint, Cherry Ice e Icy Melon; EBCREATE Blue Razz Ice y Winter Mint; Boost Mix Kiwi Passion Guava + Strawberry; V500 Cool Menthol; Dozo Sour Headbandz. Phenom: Green Crack 1, Ice Cream Cake 5.
- En simple: la página muestra lo que hay en casa después del recuento.

### [precios] Promo Blacksheep 55K y LUMA 40K; Boost Mix sale de promo — index.html
- Técnico: Blacksheep $30.000 → $28.500 (2 × $27.000), `promoOrder:2`; LUMA $26.000 → $24.500 (2 × $23.000), `promoOrder:3`; EBCREATE pasa a 4; Boost Mix $27.000 → $28.500 sin tachado y con el combo normal (2 × $27.000).
- En simple: las promos son Ice King, Blacksheep, LUMA y EBCREATE. Ninguna pierde plata con combo + 20% del pase.

### [estructura] Cartelera arriba del catálogo: Ice King y EBCREATE en grande, pasan solas — index.html, img/productos/sm/ebcreate_grupo.webp
- Técnico: `cartel:{order, photo, rib, glow, tint, scale, listPhoto, listScale}` en CATALOG. En el orden de siempre y vista grilla, `renderProducts` arma `.cartel` (tarjetas anchas `.p-card--fav` + copia de la primera para el bucle). `startCartel`: cada 4 s (contados desde que se ve y después de la intro o un detalle abierto) desliza en 1,1 s y vuelve a empezar sin salto; se frena al tocarla. Las tarjetas de la cartelera no usan `revealOnScroll` ni la pausa fuera de pantalla (eso desfasaba la copia y la foto saltaba). Abajo siguen como productos comunes (`plain`: sin tachado ni look de oferta; Ice King con la foto de uno solo). Foto EBCREATE de a 3 con los costados bajados a la misma altura.
- En simple: arriba del catálogo hay un cartel grande que va pasando solo entre el Ice King y el EBCREATE; abajo quedan como productos normales y las promos son LUMA y Blacksheep.

### [precios] Promos LUMA y Blacksheep primeras; Summer, Sweet King y Mibo en liquidación — index.html
- Técnico: `promoOrder` LUMA 1, Blacksheep 2 (Ice King y EBCREATE pasan a la cartelera). `clearance:true`: Summer $26.500 (tachado $28.500), Sweet King $25.000 (tachado $28.500), Mibo $21.000 (tachado $24.000); sin combo ni pase, todos por encima del costo.
- En simple: los que casi no se venden quedan más baratos, al final del catálogo con el cartel de liquidación.

### [estética] Lista de localidades más clara — index.html
- Técnico: `.fz-item` con fondo oscuro, nombre 15,5px, partido a la izquierda, precio 16px y debajo "Llega en el día" (verde) / "Llega al día siguiente" (naranja) con rayita del mismo color; sale el "24HS".
- En simple: al elegir la localidad se entiende de un vistazo cuánto sale el envío y cuándo llega.

### [funcional] Mensajes de WhatsApp nuevos (modelo A) — index.html
- Técnico: `newOrder` + `buildOrderMessage(order, entrega)`: Producto(s) → Entrega → Cuenta → Total → pregunta; productos y cuenta en ```monoespaciada```, un solo total con descuentos y envío, sin emojis ni "lo pago al recibir". Mismo formato en retiro, envío, reserva, THC y mayorista; consultas con "Tengo una consulta: " para seguir escribiendo.
- En simple: los pedidos llegan ordenados y fáciles de leer, con el total final una sola vez.

### [estética] Liquidación en índigo apagado (modelo D)
- Tarjeta de liquidación más oscura y azulada en lugar del violeta fuerte.
- Botón "Ver sabores" transparente con borde claro, para que combine.

### [estética] Envíos: "Llega al día siguiente" en azul lavanda
- Antes era naranja y se veía amarillo; ahora combina con la liquidación.

### [estética] Carrito: animación más grande y 🛍️ en "Tu pedido"
- La foto que cae al carrito es más grande, da un saltito y se achica menos.
- En el resumen del envío, "Tu pedido" lleva 🛍️ como el envío lleva 🛵.

### [estética] Ice King: un solo vape en el detalle y en la animación
- La foto de varios colores queda solo en la cartelera.

### [stock] Recuento 18/12 — index.html
- Técnico: 21 unidades menos que el recuento del 16/12. Bajan LUMA (Peach Mango Watermelon 1, Sour Strawberry 1, Strawberry Ice 4, Watermelon Ice 3), EBCREATE (Triple Berry 1), Blacksheep (Blue Razz Ice 1) y Phenom (Ice Cream Cake 4). Salen: Ice King Cherry Fuse, Melon Grape Menthol y Strawberry Ice; LUMA Banana, Grape y Mango Ice; EBCREATE Blackberry Grape, Strawberry Raspberry Frost y Tropical Baja; V500 Green Apple Peach Kiwi; Dozo completo (`outOfStock:true`, no vino en la lista).
- En simple: la página muestra lo que hay en casa después del recuento.

### [estética] Dozo sin stock se sigue viendo, en gris — index.html
- Técnico: flag `showSoldOut:true` (junto con `outOfStock:true`) en THC_PRODUCTS; la lista de THC lo muestra al final con `.p-card--gris` y el cartel `.p-sinstock`. No se puede comprar.
- En simple: en "Vapes con THC" el Dozo aparece gris con el cartel "Sin stock".

### [contenido] Mensaje de WhatsApp: secciones con barra y entrega más corta — index.html
- Técnico: `waSection()` arma el título "┃ Producto / Entrega / Cuenta" (también en el mayorista). En Entrega queda "Envío a domicilio" y abajo la dirección; se saca la nota de cuándo llega.
- En simple: se distingue mejor cada parte del pedido.

### [stock] Recuento 18/12 a la noche — index.html
- Técnico: 12 unidades menos que el recuento de la mañana. Bajan Ice King (Green Apple 2, Mango Magic 2, Watermelon Ice 8), Sweet King (Raspberry Orange 2), LUMA (Watermelon Ice 2), EBCREATE (Strawberry Blend 4), Blacksheep (Blueberry Watermelon 2) y Phenom (Ice Cream Cake 3). Salen: EBCREATE Triple Berry, Boost Mix Watermelon + Grape y Blacksheep Mixed Berry.
- En simple: la página muestra lo que hay en casa después del recuento.

### [stock] Recuento 19/12 — index.html
- Técnico: 17 unidades menos que el recuento del 18/12 a la noche y 3 que reaparecen (LUMA Mango Ice 1 y Banana Ice 1, Dozo Watermelon Skittlez 1). Agotados enteros: Mibo 35K y V500. Salen: Sweet King Raspberry Orange; LUMA Apple Peach, Pineapple, Sour Mango Pineapple, Sour Strawberry y Watermelon Ice; Blacksheep Blue Razz Ice. Bajan: Ice King Mango Magic 1, Summer 2, LUMA Strawberry Ice 3, EBCREATE Aurora Berries 1, Boost Mix Strawberry Kiwi + Grape Kiwi 2. Dozo vuelve a venta.
- En simple: la página muestra lo que hay en casa después del recuento.

### [estética] Sin filtro de frutas ni "Envío desde" en el detalle — index.html
- Técnico: `renderFruitFilter` deja `useful = false` y `modalShipNote` queda siempre `hidden` (el código sigue, para volver).
- En simple: al abrir un vape ya no salen los botones de frutas ni el texto "Envío desde $2.500 · Retiro gratis".

### [función] Botón "Usar mi ubicación actual" en el paso de dirección — index.html
- Técnico: `#geoBtn` (modelo B, clase `geo-b` en `#fulfillAddressStep`; también quedan `geo-a` y `geo-c`). GPS del navegador → Nominatim (OpenStreetMap, sin clave) → `geoLocality()` busca barrio/ciudad/partido en `LOCALITY_INDEX` y llama a `selectLocality`; calle + altura van a `#fulfillAddressInput`. `geoPoint` viaja como `entrega.map` y el mensaje suma "Ubicación: https://maps.google.com/?q=lat,lon". Se borra si escribe otra localidad a mano o abre otro pedido; no se guarda en el navegador.
- En simple: el cliente toca el botón, acepta compartir la ubicación y se completan solas la localidad y la calle. A vos te llega el link del mapa en el WhatsApp.

### [estética] Paso de dirección: campos que se ven como campos y resumen abajo — index.html
- Técnico: modelo `in-a` en `#fulfillAddressStep` (fondo hundido oscuro + borde, ícono `.fz-ic` adentro, labels "Localidad" y "Dirección"; quedan `in-b` / `in-c`). `#fulfillShip` pasa abajo de `#fulfillAddressInput` con filas "Pedido / Envío" y "💵 Envío: efectivo o transferencia". Textos más cortos (aviso de ubicación, "Llega al día siguiente, de 17 a 22 hs.", hint vacío cuando está listo).
- En simple: se nota dónde escribir, y el total aparece después de la dirección, con menos texto.

### [precios] V400 Ice a $26.000 (precio normal) — index.html
- Técnico: `price:27500` → `26000`, sin `originalPrice` ni `clearance` (sigue con combo y pase). Además queda el código de "cuándo llega" en 3 lugares (`zn-a` chip en el campo, `zn-b` fila del resumen, `zn-c` texto suelto), apagado hasta elegir modelo.
- En simple: el V400 Ice baja $1.500. Ojo: con combo + pase del 20% puede quedar sin ganancia.

### [estética] Recuadros un poco más oscuros y "Llega hoy / mañana" en el campo — index.html
- Técnico: `.p-dim` (capa en cada `.p-card`, `isolation:isolate`, `z-index:-1`) con `--card-dim:.22` (modelos `cards-b` .38 / `cards-c` .55). Paso de dirección con `zn-a`: chip `#fzWhen` adentro del campo de localidad ("🛵 Llega hoy" / "📦 Llega mañana" / "A coordinar" / "📦 Reserva") y sin el recuadro de aviso.
- En simple: las tarjetas se ven un toque más oscuras, el cliente ve "Llega hoy" o "Llega mañana" al elegir la localidad.

### [stock] Recuento 21/12 — index.html
- Técnico: 9 unidades menos que el 19/12. Ice King Watermelon Ice 8→7; EBCREATE Watermelon Peach Frost 4→2; Boost Mix sale Strawberry Grape + Kiwi Watermelon; Blacksheep Aloe Grape 2→1 y salen Blueberry Watermelon, Miami Mint y Sour Apple Ice. Resto y Apple sin cambios.
- En simple: la página muestra lo que hay en casa después del recuento.
