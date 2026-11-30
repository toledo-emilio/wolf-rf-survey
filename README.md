# Wolf RF Survey v2.0

Plataforma web para estudios de cobertura RF/Wi-Fi (*site survey*): captura o importación de mediciones, visualización sobre plano, diagnóstico con reglas explicables y comparación verificable ANTES / DESPUÉS.

Proyecto Integrado TCP408 · Desafío 01 Wolf-Industries.

---

## 1. Instalación (E-01)

No requiere instalación, servidor ni internet.

1. Copiar la carpeta del proyecto a cualquier computador.
2. Abrir `wolf-rf-survey.html` con un navegador moderno (Chrome, Edge o Firefox actualizados).
3. La primera vez se cargan **datos de demostración simulados** (aparece un aviso amarillo). Para un estudio real, usar **Nuevo proyecto**.

**Guardar y abrir un caso.** Los datos se guardan solos en el navegador (localStorage), pero solo en ese navegador, en ese computador y en esa dirección. Por ejemplo, lo guardado en Live Server no aparece al abrir el archivo con doble clic ni en la página publicada.

| Botón (arriba) | Qué hace | Archivo |
|---|---|---|
| 💾 **Descargar proyecto** | Guarda **todo el caso**: plano, AP, muros, puntos con mediciones, configuración, simulación y vista. Nombre automático: `Wolf_<proyecto>_<fecha>_<hora>.json` | genera **.json** |
| 📂 **Abrir proyecto** | Vuelve a dejar el caso exactamente igual. Antes muestra qué trae y pide confirmar. También se puede **arrastrar el archivo** sobre la página | acepta **.json** |
| 📥 **Importar mediciones** | Carga mediciones desde una tabla (Excel). Revisa cada fila. Mantiene el plano, los AP y los muros | acepta **.csv** |
| 📊 **Exportar mediciones** | Solo las mediciones reales, en tabla: **dataset E-02** | genera **.csv** |
| 📄 **Plantilla de mediciones** | Tabla de ejemplo con las columnas correctas | genera **.csv** |
| 📑 **Generar informe WOLF** | Informe en una pestaña nueva → Imprimir → Guardar como PDF | página → **PDF** |
| 🆕 Nuevo proyecto / 🧪 Cargar ejemplo | Caso vacío / ejemplo con datos SIMULADOS (reemplazan lo actual) | — |

Cada botón tiene un **ⓘ** que explica qué hace y qué archivo acepta o genera. **Para pasar un caso de un computador a otro, o a la página publicada:** 💾 Descargar proyecto → 📂 Abrir proyecto. Si subes una foto pesada como plano, se reduce sola a ≤ 2000 px, para que quede guardada en el navegador.

## 2. Contenido de la carpeta

| Archivo | Uso |
|---|---|
| `wolf-rf-survey.html` | La plataforma (HTML + CSS + JavaScript en un solo archivo) |
| `plantilla-mediciones.csv` | Plantilla para registrar mediciones en terreno (se abre en Excel) |
| `docs/Informe_U3_Wolf_RF_Survey.docx` | Borrador del informe técnico de la Unidad 3 |
| `README.md` | Este documento |

## 3. Flujo de trabajo (método WOLF)

**Ayuda dentro de la página:**
- **❓ Guía rápida** (arriba) explica los pasos, la diferencia entre *medido* y *calculado*, y los colores.
- Los **ⓘ** junto a cada control y a cada campo del punto (Escenario, Capa, RSSI, Bajada, Latencia, KPI…) muestran qué significa, al pasar el mouse o al tocarlos.
- En las capas calculadas, un punto sin medir se muestra como «≈ −70 (calc.)» y en gris, para no confundirlo con una medición.
- **Escenario = qué situación miras:**
  - **ANTES**, **DESPUÉS** y **⇄ Comparar** son mediciones reales.
  - **🟣 SIMULAR** es planificación: todo es calculado.
- **Capa = qué dato pinta el mapa.** En los escenarios reales:
  - 📶 *Señal en cada punto* (medida) y *Señal en toda la casa* (estimada con las mediciones).
  - 🚀 *Bajada*, *Latencia* y *SNR*, todos medidos.
  - Bajo el selector, una línea explica en palabras simples lo que se está viendo.
- **🟣 SIMULAR (diseño predictivo):**
  - Parte como **copia** de tus AP (los del DESPUÉS, o los del ANTES si aún no hay mejora) y de las ubicaciones de tus puntos.
  - Puedes mover AP, agregar un AP de prueba o puntos simulados (S1, S2…, dibujados como rombos morados), y ver la señal calculada en vivo.
  - **Nada de esto toca tus mediciones, los KPI ni el informe.**
  - El panel de un punto simulado compara la *red de hoy* con *la simulación* (por ejemplo, +43 dB) y muestra lo medido de verdad en ese lugar, si existe.
  - **✔ Usar estos AP en DESPUÉS** lleva las ubicaciones simuladas a los AP reales, para cuando los instales. **↺ Reiniciar desde mis datos** vuelve a copiar todo.
  - Subida y latencia no se simulan, porque solo se pueden medir.
  - **Tabla 🟣 SIMULACIÓN** (en el *Registro de mediciones*, con borde morado). Por punto muestra:
    - red de hoy (calc.), simulación (calc.) y el cambio;
    - el AP que lo atendería y la velocidad aproximada;
    - lo **medido real** y el **error del modelo** (medido − simulado; ✔ ≤ 6 dB).
  - Arriba de la tabla, un resumen: el área según el modelo (hoy → simulación) y el error medio. Esa comparación es la validación *predicho vs medido*.
  - **Informe:** si se usó SIMULAR, agrega el **Anexo B — Simulación (diseño predictivo, calculado)**, marcado como sección calculada, con su figura, su tabla y su resumen. El dataset queda como **Anexo A — mediciones reales**.
  - Ni los KPI, ni las reglas, ni el CSV incluyen lo simulado.

1. **W: Qué y por qué.** *Configuración del estudio → Proyecto*: nombre, sitio, analistas, dispositivo y herramienta. Definir los KPIs (RSSI objetivo, umbral crítico, bajada mínima, latencia y pérdida máximas).
2. **O: Observar.**
   - Subir el plano (PNG/JPG) y ajustar la escala en px/m.
   - Arrastrar el **Router** a su posición real y completar su banda, canal, ancho y potencia en el *Inventario de APs*.
   - Escenario **ANTES**: hacer clic en cada ubicación medida y escribir los valores tomados con WiFiman: RSSI, velocidad de enlace, bajada, subida y latencia. Banda, canal y ancho se completan solos con el AP que da mejor señal, y dispositivo y herramienta se copian del punto anterior; se revisan en **Más datos (opcional)**, junto con ruido, jitter y pérdida si la app los muestra.
   - Instalar la mejora (AP de apoyo), agregarla en el inventario marcando solo **DESPUÉS** y volver a medir **los mismos puntos**.
     - **📋 Copiar ubicaciones de ANTES** (en la tabla DESPUÉS, o al elegir DESPUÉS por primera vez) crea todos los puntos en la misma posición, con su nombre y nota. Copia **solo la ubicación**: las mediciones quedan vacías y el punto aparece como *⏳ pendiente*.
     - **Siguiente pendiente →** salta al próximo punto sin medir (P1 → P2 → …), con el cursor listo en RSSI.
     - Para un solo punto se puede usar **Crear Pn en DESPUÉS**.
     - Los puntos pendientes no cuentan en los KPI, las reglas ni los mapas. La fecha se pone sola al escribir la primera medición, y el informe lista las ubicaciones que quedaron sin medir.
   - **ANTES y DESPUÉS son dos mediciones reales**, no modos de edición. ANTES es la casa como está hoy y DESPUÉS es la casa con la mejora instalada, medida de nuevo.
     - Cada punto pertenece a la medición en que se creó, la que esté elegida arriba en *Escenario*. En el formulario aparece como *Medido en* (solo lectura). El enlace *corregir* está solo para cuando un punto se creó en el escenario equivocado.
     - **⇄ Comparar** muestra las dos mediciones juntas y el mapa de mejora. En ese modo no se agregan puntos.
     - Cada AP indica en qué medición existe: el router en las dos y el AP de apoyo solo en DESPUÉS.
3. **L: Relacionar.** Revisar las capas (RSSI medido, SNR, bajada, latencia, RSSI predicho, RSSI estimado), el mapa de calor, los KPIs y los **hallazgos** del motor de reglas.
   - Los hallazgos se agrupan en **ANTES**, **DESPUÉS** y **⇄ Comparación** (grupos plegables, cada uno ordenado por prioridad). El escenario elegido arriba decide qué grupos se ven.
   - La comparación incluye la tabla **«qué se resolvió»**: por cada regla, cuántos puntos afectaba en ANTES y en DESPUÉS, con el resultado (✔ resuelto o mejoró, = sigue igual, ✖ empeoró, ⚠ nuevo).
   - El informe usa la misma estructura, y su tabla de acciones indica el escenario de cada una.
   - **Gráfico «¿Cuánto mejoró la señal en cada lugar?»**:
     - una fila por punto (con su ubicación), con fondo por zona (crítica / regular / buena);
     - una flecha de ANTES a DESPUÉS, verde si mejoró y roja si empeoró (±2 dB cuenta como igual);
     - el cambio escrito al final de cada fila, un resumen arriba (cuántos mejoraron o empeoraron) y la línea «Cómo leerlo».
   - **Informe para lectores nuevos:** el recuadro **«Cómo leer este informe»** (glosario de RSSI, dB, SNR, Mbps, ms, AP, bandas, colores, medido vs calculado y reglas) y una línea **«Cómo leerla»** bajo cada figura.
4. **F: Avanzar.** Aplicar las recomendaciones priorizadas, volver a medir y pulsar **Generar informe WOLF**. El informe se abre en una pestaña nueva y se guarda como PDF con *Imprimir → Guardar como PDF*.

## 4. Formato CSV

Separador `,` o `;` (se detecta solo). Los decimales pueden ir con punto o coma. Encabezados reconocidos:

```
id,escenario,x,y,fecha,dispositivo,herramienta,banda,canal,ancho_mhz,ap_conectado,rssi_dbm,ruido_dbm,snr_db,enlace_mbps,bajada_mbps,subida_mbps,latencia_ms,jitter_ms,perdida_pct,repeticiones,nota
```

- `escenario`: `ANTES` o `DESPUES` (con o sin tilde).
- `ap_conectado`: nombre del AP al que estaba conectado el celular (como aparece en el inventario). Se ve en WiFiman y en el mapa como una línea del punto a su AP; si queda vacío, la página asume el AP con mejor señal.
- `x`, `y`: posición en píxeles de la hoja (1125×630 sin plano, o el tamaño del plano subido). Si faltan, el punto aparece en una grilla provisoria y se arrastra a su lugar.
- Cada fila necesita al menos `rssi_dbm` o `bajada_mbps`.
- El SNR se calcula solo como `rssi − ruido` cuando no se informa directamente.

**Revisión de datos (al escribir y al importar):**
- Un valor **imposible** no se guarda: queda vacío y no entra a los KPI ni a los mapas. La página dice por qué.
  - RSSI fuera de −100 a −10 dBm. Si se escribe `55`, sugiere que faltó el signo menos.
  - Bajada o subida sobre 2500 Mbps.
  - Latencia o jitter negativos.
  - Pérdida fuera de 0–100 %.
  - Banda distinta de 2.4, 5 o 6 GHz, o un canal que no existe en esa banda.
- Un valor **sospechoso** se guarda, pero aparece ⚠ en la tabla y en el formulario:
  - Bajada mayor que la velocidad de enlace.
  - Ruido mayor o igual que la señal.
  - RSSI sobre −25 dBm.
  - AP conectado que no está en el inventario.
  - Canal poco común.
- Al importar un CSV se listan los problemas por número de fila antes de confirmar. El informe declara el resultado de la revisión en *Limitaciones*.

Si Excel muestra todo en una sola columna: *Datos → Texto en columnas → Delimitado → coma/punto y coma*.

## 5. Motor de reglas

| Regla | Detecta | Condición |
|---|---|---|
| R1 | Cobertura insuficiente | RSSI < umbral crítico |
| R2 | Señal buena con servicio deficiente | RSSI ≥ objetivo y (bajada < mínima o latencia > máxima o pérdida > máxima) |
| R3 | Posible interferencia | SNR < 20 dB con RSSI ≥ umbral |
| R4 | Solapamiento de canal entre APs | Frecuencias solapadas en la misma banda (co-canal o adyacente) |
| R5 | Cambio brusco de señal | Δ RSSI ≥ 12 dB entre puntos a menos de 2 m |
| R6 | Calidad de muestreo | Menos de 10 puntos, falta de contexto, sin prueba activa o menos de 3 repeticiones |
| R7 | AP de apoyo en modo repetidor | Tipo de AP = repetidor inalámbrico (backhaul compartido) |
| R8 | Verificación de la mejora | Comparación de pares ANTES/DESPUÉS con el mismo `id` |
| R9 | Cliente pegado (*sticky client*) | El punto estaba conectado a un AP que, según el modelo, da ≥ 8 dB menos que el mejor AP disponible |

Cada hallazgo incluye la evidencia, la causa probable, la recomendación, la prioridad, el beneficio y la prueba de verificación.

## 6. Modelo de predicción (multi-muro)

`RSSI(d) = RSSI_1m(2.4 GHz) + Δbanda + (Ptx − 20) − 10 · n · log10(d) − Σ pérdidas de los muros cruzados`. El cliente se asocia al AP con mejor señal.

- **La banda del AP sí cambia la predicción:** Δbanda = 0 dB en 2.4 GHz, −7 dB en 5 GHz y −8 dB en 6 GHz (pérdida extra en espacio libre, `20·log10(f / 2437 MHz)`). Cada material tiene además una pérdida para 2.4 GHz y otra para 5/6 GHz.
- **Canal y ancho se eligen de una lista** con solo los valores válidos de la banda: 2.4 GHz usa los canales 1 a 13 (★ 1, 6 y 11 no se solapan) con 20 o 40 MHz; 5 GHz usa 36-48, 52-144 (DFS) y 149-165 con 20, 40, 80 o 160 MHz. Si un canal no admite el ancho elegido, el ancho se reduce solo.
- **Equipos de doble o tribanda:** en cada AP (clic sobre él o **✎ Radios** en el inventario) se marcan las bandas que emite (☑ 2.4 ☑ 5 ☐ 6 GHz), cada una con su canal y ancho. Los AP nuevos vienen en doble banda, y el AP de apoyo copia los canales del router.
- **Banda del mapa predicho** (aparece junto a *Capa* con "RSSI predicho"):
  - *Automática (Smart Connect)*: en cada lugar se usa 5/6 GHz si la señal llega con ≥ −70 dBm y 2.4 GHz si no, como hace un router con un solo nombre de red.
  - *Solo 2.4 / 5 / 6 GHz*: para comparar el alcance de cada banda.
- **En cada banda:** el gráfico de canales y la regla R4 revisan cada radio por separado. Al crear un punto, la banda propuesta es la que elegiría el celular en ese lugar. La calibración y el Δ medido − modelo usan la banda registrada en el punto.

- **🧱 Dibujar muro:** elige el material, haz clic en el inicio y clic en el final. Los muros se encadenan, se enderezan solos si están casi horizontales o verticales, y se pegan a las esquinas de muros existentes. Para terminar: Esc, doble clic o clic derecho.
- Pérdidas por defecto (2.4 / 5 GHz): volcanita 3 / 4 dB, puerta de madera 3 / 5 dB, vidrio 2 / 4 dB, ladrillo 8 / 15 dB, hormigón 12 / 25 dB, metal 20 / 30 dB. Son valores típicos de tablas de la industria (Aruba/ORNL, Interline) y se editan en *Configuración → Materiales de muro*.
- Para cambiar el material de un muro o borrarlo: modo **✋ Solo mover** y clic sobre el muro.
- Con muros dibujados, el exponente `n` suele quedar entre 2,0 y 2,5, porque cada muro ya resta su propia pérdida.
- **Sombras suaves en el dibujo:** en las capas *RSSI predicho* y *RSSI estimado*, el borde de la sombra de cada muro se suaviza unos 35 cm. Así se aproxima la difracción (la señal rodea un poco las esquinas) y el mapa queda en degradado, sin escalones. Es solo visual: los valores bajo el cursor, los KPIs, el área y las sugerencias usan el modelo sin suavizar.
- **Los AP deben estar donde estaban al medir.** Si las mediciones no calzan con su ubicación (error típico > 10 dB, sin contar el sesgo medio), aparece un aviso sobre el mapa con la capa estimada, y el área se marca como **poco confiable** en el panel de KPIs y en el informe. Ejemplo: "P1 midió −42 dBm y el modelo espera −66. ¿El Router está en su lugar real?".
- Arrastrar un AP cambia la vista a *RSSI predicho* (también desde la capa estimada), porque esa capa sigue al AP. La capa estimada está amarrada a las mediciones y no se movería con él.
- Arrastrar un AP recalcula en vivo la capa **RSSI predicho** y su mapa de calor. **Los muros y el modelo nunca modifican las mediciones reales.**
- **Capa "RSSI estimado (modelo + mediciones)":** cubre toda la planta como el mapa predicho (la señal sale del AP y los muros hacen sombra), pero corregido con lo medido.
  - En cada punto vale el residuo `medido − modelo`. La corrección en cualquier lugar es el **promedio de los residuos** más un **residuo local** (IDW) que se desvanece a unos 4 m del punto medido más cercano.
  - En cada punto medido el mapa coincide con la medición; lejos de los puntos manda el modelo con la corrección media.
  - Usa siempre la banda automática. **Es una estimación, no una medición**, y así aparece en la leyenda y en el informe (Figuras 4b y 4c).
- **Cobertura por área (KPI K6):** el panel de KPIs y el informe muestran qué % de la superficie tiene RSSI ≥ objetivo y qué % queda bajo el umbral crítico, según la capa estimada.
  - La superficie es el rectángulo que encierra los muros (la casa); sin muros, todo el mapa.
  - Complementa al K1, que cuenta puntos. Si un escenario no tiene RSSI medido, el K6 no se evalúa.
- **📍 Sugerir AP de apoyo** (botón sobre el mapa): prueba cientos de ubicaciones dentro de la casa y marca las 3 mejores (★1, ★2, ★3) con el % del área que quedaría cubierta.
  - Base: la red de ANTES (estimada) más el AP de apoyo (el que está solo en DESPUÉS, o uno nuevo doble banda) predicho con el modelo y la corrección media de tus mediciones.
  - Si el apoyo es **repetidor o mesh**, solo considera lugares donde llega del router ≥ −67 dBm, porque retransmite por Wi-Fi.
  - El botón **Mover/Crear AP en ★n** lo deja ahí y cambia la vista a DESPUÉS con la capa estimada. Es una sugerencia del modelo: se confirma midiendo el DESPUÉS.
- **Valor bajo el cursor:** al pasar el mouse por el mapa se ve la señal en ese lugar según la capa (estimada, predicha o interpolada), la banda, el AP que atiende y la distancia. En *⇄ Comparar* muestra ANTES, DESPUÉS y el cambio.
- **Calibrar con mediciones** busca por mínimos cuadrados el `RSSI_1m` y el `n` que mejor se ajustan a los datos reales (con los muros incluidos) e informa el error RMSE.

### 6 GHz (Wi-Fi 6E / Wi-Fi 7)
- **Anchos de canal:** 20, 40, 80, 160 y **320 MHz** (Wi-Fi 7). Se valida que el bloque del canal quepa en la banda (5925–7125 MHz).
- **Canales PSC** (5, 21, 37, 53…, uno cada 80 MHz): aparecen marcados con ★ PSC en el AP. La sugerencia de canal libre usa solo PSC, y se avisa si un AP de 6 GHz no incluye uno, porque los celulares los buscan primero.
- **Muros:** en 6 GHz se usa la pérdida de 5 GHz + 2 dB, por la mayor frecuencia.
- **Smart Connect tribanda:** el modelo elige 6 GHz si llega con ≥ −70 dBm, si no 5 GHz, y si no 2.4 GHz, como los equipos Wi-Fi 6E/7.
- **Gráfico «Canales en uso» de 6 GHz:** en la página y en el informe (Figura 5c). Aparece solo si algún AP tiene esa banda.
- **Velocidad aproximada** en la simulación: considera la modulación más alta de Wi-Fi 6E/7 y anchos de hasta 320 MHz.

## 6b. Plano, escala y zoom

- **🗺️ Subir plano** (PNG/JPG) o arrastrar la imagen sobre el mapa. El mapa toma la forma del plano.
- **📏 Fijar escala:** clic en los dos extremos de una pared de largo conocido y escribir los metros.
- **Alcance** (aparece con las capas medidas): hasta qué distancia de un punto medido se pinta el mapa de calor (3, 4, 6 o 10 m; por defecto 4 m). El color es pleno cerca del punto y se desvanece hacia el borde. *Todo el plano* extrapola lejos de los puntos y la leyenda lo advierte.
- **📐 Hoja** (botón en la barra de arriba, junto a *Subir plano*): muestra el tamaño actual y permite cambiarlo (solo sin plano):
  - 25 × 14 m (normal), 35 × 20 m (casa grande con patio), 50 × 28 m (terreno o local), 75 × 42 m (colegio u oficina) o 100 × 56 m (bodega o edificio).
  - **Personalizado…**: largo y ancho en metros, entre 5 y 200 m.
  - **Lugares grandes:** lo más práctico es subir el plano y fijar la escala, porque así el tamaño no tiene límite. El mapa se dibuja a la resolución de la pantalla y *Sugerir AP* prueba hasta ~500 ubicaciones, para que todo siga respondiendo rápido.
  - Al cambiarla, lo dibujado queda centrado y las distancias reales no cambian, así que los resultados son los mismos.
  - Si lo dibujado no cabe en la hoja elegida, la página avisa y no la cambia.
  - Con un plano subido, la hoja toma el tamaño de la imagen.
- **Zoom:** rueda del mouse o botones − / ⤢ Ajustar / ＋, de 1× (hoja completa) a 8×. Con zoom, arrastra el fondo (o usa el botón central del mouse) para desplazarte.
  - **⤢ Ajustar**: el 1.er clic centra la casa (muros, puntos y APs) con ~1 m de margen; el 2.º vuelve a la hoja completa.
  - Los textos, puntos y APs se ven siempre del mismo tamaño aunque el mapa se agrande con la ventana. El mapa se dibuja a la resolución de la pantalla, así que se ve nítido.

## 7. Limitaciones

- El navegador no puede leer el hardware Wi-Fi: las mediciones se toman con una app externa (por ejemplo WiFiman) y se ingresan o importan. Esto es una decisión de arquitectura: adquisición desacoplada del análisis.
- El mapa de calor medido (IDW) solo interpola hasta el alcance elegido (4 m por defecto). Las zonas sin color no fueron muestreadas.
- La capa **RSSI estimado** cubre toda la planta, pero fuera de los puntos medidos depende del modelo: su exactitud se juzga con el RMSE de la calibración.
- El modelo multi-muro usa pérdidas típicas por material y no considera muebles, personas ni reflexiones: es una aproximación que se valida con el RMSE.
- Usar solo en redes propias o autorizadas. No se guardan credenciales ni tráfico.
