# Entrenador Piper Arrow III (PA-28R-201) — Escuela de vuelo

App independiente (no toca las del C172). Tren retráctil, hélice de paso constante (MP + rpm), inyección, dos depósitos con selector, bomba eléctrica, mando circular por defecto, 23 lecciones y 4 checklists (arranque, despegue, aterrizaje GUMP, emergencia).

Publicar: sube la carpeta entera a Netlify Drop / GitHub Pages / Vercel (index.html, manifest.json, sw.js e iconos juntos). Instalar en iPhone: Safari → Compartir → Añadir a pantalla de inicio.

## Límites (honestos)
- Modelo simplificado, NO validado contra un avión real. Inercias y geometría del tren estimadas.
- Desde la v7 el modelo se contrasta con el POH del PA-28R-201 (informe VB-1612, sección 5): ver «Cambios v7» y `banco-poh/`.
- Extensión automática del tren modelada de forma didáctica: selector arriba + IAS < 88 kt + MP < 14,5" en vuelo → tren abajo (botón AUTO = override). Los umbrales son una aproximación mía, no cifras del POH. Valores de procedimiento didácticos: verifícalos con tu POH.
- Solo para aprender procedimientos y sensaciones; no sustituye instrucción real.

## Cambios v7 (modelo contrastado con el POH del PA-28R-201)
Fuente: POH HB-PQY, rev. 30 (informe VB-1612, 12-jul-1995), sección 5. Las gráficas del POH son nomogramas escaneados: se usaron los **puntos de ejemplo impresos en cada gráfica** (exactos) y un punto leído a mano (ascenso a nivel del mar, ±40 fpm). El anemómetro del Arrow casi no tiene error de calibración (Fig. 5-3, ≤ 1 kt), así que IAS ≈ CAS.
- Parámetros reajustados (banco `banco-poh/`, ajuste Nelder–Mead en `fit_arrow.js`): empuje estático, rendimiento de hélice, CD0, k, resistencia de flaps/tren/molinete, sustentación de flaps, CL0/CLe, ángulo de pérdida, rodadura/frenos, consumo, potencia a baja admisión y momento de rotación.
- Resultados frente al manual (v6 → v7): crucero TAS 16 % → 3 % (error medio), consumo 7 % → 1 %; ascenso a 6 000 ft −2 % → 0 %; pérdida −6 % → < 2 %; rodadura de aterrizaje −25 % → −1 % (total −30 % → −9 %); rodadura de despegue con flaps 25° −31 % → +2 %, sin flaps −49 % → −16 %; planeo ≈ 9 : 1 (POH 9,1 : 1).
- Bocina de pérdida: margen por defecto 3,2° → 2,6° (con el nuevo ángulo de pérdida sonaba a ≈ 14 % sobre la pérdida).
- La extensión automática del tren (didáctica) afecta al planeo y a las pérdidas en ralentí: el banco usa el override.
- Límites: el POH da la rodadura sin flaps 1,7 veces la de 25°, más de lo que sale de la física (V²); el modelo no llega (−16 %). La distancia sobre 50 ft depende de la técnica del piloto automático del banco (+19 % con 25°). Ascenso a nivel del mar: −6 % frente a la lectura de la gráfica. Crucero al 55 %: −3/−4 %.
- Con la v7 bajan: el parámetro de resistencia al molinete (el POH implica un planeo de 9 : 1, que exige una hélice parada en molinete con mucha resistencia).

## Cambios v2
- Morro de cabina más pequeño.
- Mando elíptico (por defecto) con un solo volante claro estilo Piper: lados = alerones, arriba/abajo = cabeceo. Ajustes permite volver al circular/clásico.
- Palancas con colores de cabina Piper: gas negra, hélice azul, mezcla roja.
- Vista de cabina propia (colores y marcos de cada modelo).
- Panel de mandos y escenario ~1/3 más bajo; instrumentos redondos ocupan el ancho del móvil; (Arrow/L-39) tren como palanca vertical.


## Terreno procedural (arrow-v3)
Paisaje: **Campiña de cereal**. Parcelas rectangulares de cereal/rastrojo/barbecho con surcos, pivotes de riego circulares, páramos con mesetas (~65 m), olivares en hileras, embalse, carreteras en cuadrícula, pueblos con silos, aerogeneradores y sierra nevada lejana al este (>25 km).
- Relieve real en la física: el suelo, el efecto suelo y el choque leen la altura del terreno. La altitud del altímetro sigue siendo sobre el nivel del aeródromo (MSL); `aglFt` (altura sobre el suelo) está en el estado. Choque si la velocidad de cierre contra el terreno supera 6 m/s o la pendiente es >35° a más de 12 m/s.
- El aeródromo y su entorno son llanos (rampa suave), así que despegue, aterrizaje y lecciones no cambian.
- Detalle por shader (campos, caminos, bosque, agua, roca/nieve) + árboles, casas, iglesias... instanciados en trozos de 400 m alrededor del avión.
- Ajustes → «Relieve»: completo / ligero (menos objetos) / no (suelo plano anterior).
- Si el shader falla, cae a colores por vértice; si todo el terreno falla, queda el suelo plano antiguo.
- Procedural: no es un lugar real. La versión anterior se mantiene aparte, sin cambios.

## Cambios v8 — ayudas de pilotaje en pantalla (portadas del C172 v8)
La física no cambia. Cuatro botones nuevos bajo los pedales (y en Ajustes → Ayudas de pilotaje; activas por defecto en móvil/tableta, apagadas en ratón y teclado):
- TIMÓN A: pedal automático (anula el derrape y la guiñada adversa).
- ALAS: al soltar el mando de alabeo vuelve a 0° y limita el alabeo (límite: 40°).
- TRIM A: al soltar el mando de cabeceo mantiene la actitud/velocidad (compensador automático).
- VEL: recorta el recorrido de los mandos por encima de 90 kt (efecto ∝ V²), mínimo 60 %.
Se apagan en el suelo y en las lecciones. Prueba en banco (crucero, alabeo 0,45 durante 3 s y soltar): sin ayudas el avión queda en espiral descendente; con ayudas vuelve a alas niveladas y mantiene el cabeceo.

## Cambios v9 — identidad visual propia (aviación general analógica de los 70)
Interfaz: paleta nogal/crema/ámbar, tipografía humanista, botones con relieve, esferas mate con bisel cromado y numeración marfil, HUD en crema, icono nuevo.
Cabina 3D rehecha: techo de vinilo con costuras, viseras recogidas y rejillas de ventilación, montante central con goma y brújula colgante con rosa de rumbos, visera negra con rejilla de altavoz y desempañadores, marcos de puerta y reposabrazos acolchados. La hélice sigue girando con las rpm. Disposición de mandos y física sin cambios.

## Cambios de esta versión — manejo táctil

- **Ayuda visual de aproximación** (activable en Ajustes): tarjeta con velocidad objetivo en grande y «ahora N · OK / REDUCE / AÑADE», cruz de eje y senda (3°) hacia la pista 36, distancia y rumbo. Solo aparece en final corta, en vuelo libre; no en lecciones.
- **Giroscopio**: zona muerta ajustable (0–8°, por defecto 2°) además del botón «Centrar» de un toque.
- **Modo una mano** (botón «1 MANO», rota: desactivado → mano derecha → mano izquierda): mando a un lado, botones grandes, panel con lo esencial (VEL, ALT, V/S, RUMBO, GAS y flaps). Activa las ayudas de coordinación y alas niveladas.
- **Pausa automática** al salir de la app o con una llamada; la etiqueta «PAUSA» es táctil para reanudar.
- **Gráficos bajos** (Ajustes → recarga): sin antialias, resolución 1×, tope de 30 fps para que el móvil no se caliente.
- **Vibración** en pérdida y en toma: solo Android. iPhone/Safari no tiene API de vibración.
- Sin probar en móvil real: verificado en navegador sin pantalla (aproximación, pausa, una mano, gráficos bajos, 0 errores).
