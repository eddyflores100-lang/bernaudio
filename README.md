# BernAudio Model 80

Herramientas web de análisis de audio y simulación de arreglos de subgraves.
HTML, CSS y JavaScript, con procesamiento de audio local mediante Web Audio.

- [Analizador de audio](app.html)
- [Simulador de subgraves](subs.html)
- [Sitio publicado](https://bernaudio.utalabs.tech)

## Qué probar primero

- **Sin micrófono:** abre el [simulador de subgraves](https://bernaudio.utalabs.tech/subs.html). Cambia la separación entre fuentes y compara cómo cambia el mapa relativo y el patrón polar. Es campo libre ideal, no una predicción de tu sala.
- **Con micrófono:** abre el [analizador](https://bernaudio.utalabs.tech/app.html), permite la entrada y compara el RTA y el espectrograma con la misma fuente sonora. Para SPL absoluto, calibra toda la cadena con una referencia conocida.

Si te sirve para preparar una prueba de sonido, guarda el repositorio con una estrella. Si detectas un problema, [indica navegador, dispositivo y modo de medición](https://github.com/eddyflores100-lang/bernaudio/issues).

## Herramientas

| Módulo | Uso y límites |
| --- | --- |
| RTA | Espectro por bandas, promediado y picos de la entrada seleccionada. |
| Espectrograma | Evolución de frecuencia y nivel, dibujada en Canvas 2D. |
| SPL | Fast/Slow y Leq integrados sobre el tiempo de audio capturado. El nivel absoluto requiere calibrar toda la cadena con una referencia conocida. |
| Transferencia | Magnitud, fase y coherencia con referencia interna o referencia cableada al canal 2. |
| Delay Finder | Estimación temporal con capturas secuenciales o dos entradas independientes. Revisa la correlación antes de interpretar el resultado. |
| Impulso | Estimación mediante barrido; sensible al ruido, la latencia y el procesamiento del dispositivo. |
| Corrección del micrófono | Importación de curva de frecuencia. La curva no calibra por sí sola el nivel SPL absoluto. |
| Generador | Ruido, tono y barrido. Empieza con un nivel de salida bajo. |
| Arreglos de subgraves | Modelo de fuentes puntuales con mapas, polar y delays. No incluye la respuesta completa de cajas ni de salas. |

La portada muestra una **simulación con datos sintéticos**. Abre `app.html` para
analizar una entrada real y `subs.html` para configurar una simulación de subgraves.

## Modo de campo para teléfono y tablet

Abre [el analizador](app.html) a través de HTTPS. BernAudio se instala como una
**Progressive Web App (PWA)** desde el navegador; no es todavía un APK o IPA
publicado en las tiendas de aplicaciones.

- **Android:** Chrome puede mostrar «Instalar app». Si no aparece, abre el menú
  ⋮ y busca «Instalar aplicación» o «Añadir a pantalla de inicio».
- **iPhone/iPad:** abre el sitio en Safari, pulsa Compartir y elige «Añadir a
  pantalla de inicio». Conserva «Abrir como app web» cuando se muestre.
- **Tablets y escritorio:** usa la opción de instalar que ofrece el navegador.

La app tiene iconos rasterizados y vectoriales, accesos directos a Campo y SPL,
un indicador de conexión y un aviso de actualización que no fuerza la recarga
durante una medición. Abre BernAudio una vez con internet para almacenar la
interfaz y sus módulos de audio. Después puede abrir la interfaz y realizar
capturas locales sin conexión, siempre que el navegador conserve la caché y
permita el micrófono. El asistente IA, el clima y las actualizaciones necesitan
internet.

### Medir una presentación por zonas

1. Inicia la captura de micrófono y comprueba que no hay saturación.
2. Usa el mismo teléfono, micrófono, orientación, altura y configuración durante
   todo el recorrido.
3. Abre **Campo / zonas**, escribe el evento y actualiza el ambiente si deseas
   asociar el tiempo meteorológico a la ubicación.
4. Mide al menos 1.5 segundos en cada posición (FOH, centro, laterales, fondo).
   Guarda la zona y reinicia el intervalo SPL antes del siguiente punto.
5. Exporta la sesión JSON para conservar Leq, min/max, espectro resumido,
   comparación TF disponible, hora, datos ambientales y GPS solo cuando se haya
   autorizado expresamente.

El diferencial dB se compara con el primer punto de la sesión. Es una
comparación relativa si no está calibrado. No compara de manera metrológica
micrófonos o teléfonos diferentes. El plano de zonas es esquemático: representa
posiciones de escucha, no una cartografía geográfica ni una predicción de cobertura.

### Recuperación y respaldo local

El modo Campo guarda automáticamente el borrador de las zonas en el
almacenamiento local del dispositivo. Al volver a abrir la app, debes pulsar
«Recuperar borrador» para restaurarlo; no se incorpora en silencio a una nueva
sesión. Puedes eliminar el borrador local desde Campo / zonas. Si habilitaste
GPS en una medición, esas coordenadas también pueden quedar en el borrador local.
El borrador no contiene audio bruto ni se transmite a la nube. Exporta el JSON
de la sesión como copia independiente; borrar los datos del navegador elimina
el borrador y la calibración local.

### Requisitos del clima

El endpoint de ambiente usa WeatherAPI.com mediante el Worker de Cloudflare.
Configura la clave como secreto del Worker con nombre exacto
`WEATHERAPI_KEY`; no la pongas en HTML, JavaScript, repositorio ni parámetros
del navegador. Sin esa clave, la interfaz seguirá midiendo y mostrará que los
datos meteorológicos no están configurados. El servicio consulta ubicación solo
cuando el usuario pulsa **Actualizar ambiente**.

La presión, temperatura, humedad y viento son contexto de un proveedor externo,
no medidas del barómetro del teléfono ni de una estación colocada junto al PA.
Para registrar condiciones puntuales en el escenario se recomienda una estación
meteorológica local conectada mediante una integración explícita.

## Asistente BernAudio AI

El analizador incorpora un asistente técnico que interpreta resúmenes de SPL,
RTA y transferencia, y explica comparaciones guardadas. La inferencia se ejecuta
en Cloudflare Workers AI; no se transmite audio bruto ni identificadores de
dispositivos. El asistente es consultivo: no cambia controles ni opera hardware.
Consulta [la arquitectura y despliegue del asistente](workers/assistant/README.md).

## Ejecutar localmente

No hace falta compilar la aplicación. Desde la raíz del repositorio:

```bash
python3 -m http.server 8080
```

Abre `http://localhost:8080`. El micrófono necesita HTTPS o localhost y permiso del
usuario. No abras la app directamente mediante `file://`.

Para comprobar el proyecto con Node.js y npm:

```bash
npm test
npm run check
```

Después de modificar CSS o JavaScript, ejecuta `npm run version-assets` y guarda
los cambios de las páginas antes de publicar. Los identificadores de contenido
evitan reutilizar código de audio anterior desde la caché del navegador/CDN.

La aplicación se puede servir en un alojamiento estático. Para GitHub Pages, el
contenido está en la raíz y `CNAME` contiene el dominio personalizado. Cambia ese
archivo si publicas una copia en otro dominio.

## Preparar una medición

1. Selecciona la entrada y comprueba que la señal no satura.
2. Carga la curva del micrófono si está disponible; calibra por separado el nivel
   si necesitas interpretar SPL absoluto.
3. Para transferencia de dos canales, conecta una referencia por cable al canal 2
   y verifica que el navegador entrega entradas independientes.
4. Empieza las señales de prueba con poco nivel y verifica la salida física antes
   de aumentarlo.
5. Contrasta los resultados y conserva las exportaciones que necesites.

La selección de dispositivo, el número de canales, la frecuencia de muestreo, la
latencia y el procesamiento automático dependen del navegador, el sistema y el
hardware. Los dispositivos móviles pueden imponer límites adicionales.
BernAudio no es un sonómetro certificado ni garantiza precisión instrumental.

## Captura y exportaciones

La captura utiliza `AudioWorklet` cuando está disponible. Si no puede cargarse,
utiliza una ruta de compatibilidad con `ScriptProcessor` en el hilo principal;
esta ruta puede ser más sensible a la carga de la interfaz. La app informa del
motor activo y comprueba los canales reportados por la entrada antes de permitir
los modos de dos canales. Seleccionar «2 canales» no garantiza que el dispositivo
los entregue.

Las lecturas aparecen como estimadas hasta que el usuario realiza o declara la
calibración de nivel. Esa declaración debe revisarse al iniciar otra captura o
cambiar la entrada o la ganancia. No es una certificación del instrumento.

El CSV de SPL incluye la fecha de exportación, la duración medida, ponderación,
respuesta temporal, offset, estado de calibración declarado y tiempos relativos
de las muestras del historial. El informe de sesión JSON añade la frecuencia de
muestreo, los canales, la ruta de captura y la curva de corrección disponible.

## Demostración y entrega QA

Consulta la [guía de demostración y entrega QA](docs/DEMO_HANDOFF.md) para presentar la aplicación, revisar las pruebas virtuales y ejecutar el guion físico P01–P12.

## Validación con hardware real

Las pruebas automatizadas no sustituyen la validación física de micrófonos e interfaces. Consulta el [protocolo de validación de hardware](docs/HARDWARE_VALIDATION.md) para registrar la cadena, comprobar calibración, transferencia, delay e impulso y documentar compatibilidad por dispositivo.

## Datos y privacidad

El código procesa las muestras en el navegador y no incorpora envío de audio ni
mediciones a un servidor. La calibración de nivel y la curva del micrófono pueden
persistir en `localStorage`; se eliminan borrando los datos del sitio. Las
exportaciones se descargan al dispositivo.

Cargar el sitio realiza solicitudes al alojamiento y a Google Fonts. El
Service Worker almacena solo el shell y recursos estáticos del mismo origen;
no almacena peticiones POST, la API ambiental ni conversaciones del asistente.
El primer uso e instalación requieren conexión. La disponibilidad de captura
offline depende de que el navegador conserve la caché, conceda el micrófono y
mantenga la aplicación abierta. Consulta
[Privacidad](privacy.html), [Términos](terms.html) y [Licencias](licencias.html).

## Código

- `js/app/`: motor de audio, DSP y módulos del analizador.
- `js/subarray.js` y `js/subarray-ui.js`: modelo y controles del simulador.
- `js/main.js`: navegación y visualizaciones sintéticas de la portada.
- `css/`: estilos de portada, aplicación, simulador y documentos legales.

Reporta problemas en [GitHub Issues](https://github.com/eddyflores100-lang/bernaudio/issues)
con navegador, sistema, interfaz y pasos para reproducirlos. No incluyas datos
personales ni grabaciones sensibles en incidencias públicas.

Código bajo [MIT](LICENSE), © 2026 Alicelabs LLC. La licencia no concede derechos
sobre las marcas del proyecto; consulta el aviso de marca incluido en `LICENSE`.

## Comparación de transferencia A/B/C

El módulo de función de transferencia conserva hasta tres trazas por sesión. Guarda primero **A** como referencia y después captura **B** y **C**. El resumen presenta **B − A** y **C − A**, ambos contra la misma traza base; no compara C contra B. Para cada par calcula la diferencia media y máxima de magnitud, coherencia media y cantidad de bins válidos en el rango común. Cuando las trazas tienen distintas frecuencias de muestreo o tamaños FFT, interpola la traza comparada sobre las frecuencias de A. Los resultados solo son comparables si la cadena, posición, ganancia y condiciones de captura se mantienen controladas.
