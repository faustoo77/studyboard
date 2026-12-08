# StudyBoard

App web para organizar la cursada universitaria: materias, cronograma por unidades, parciales con cuenta regresiva, sesiones de estudio, estadísticas y un módulo de repaso con IA.

Es un único archivo HTML, sin framework, sin build y sin backend.

**Demo en vivo:** https://TU\_USUARIO.github.io/studyboard/


La demo carga datos de ejemplo la primera vez que se abre. Todo lo que se cargue después queda guardado solo en tu navegador.

## Qué hace

\* \*\*Materias:\*\* carga de PDFs por materia, con visor propio y extracción de texto.
\* \*\*Cronograma:\*\* línea de tiempo por unidades, con temas, estado de avance y PDFs asignados a cada unidad.
\* \*\*Parciales:\*\* cuenta regresiva y plan de estudio generado automáticamente según los días que faltan.
\* \*\*Misiones y objetivos:\*\* metas de estudio con progreso, dificultad y fecha límite.
\* \*\*Sesiones:\*\* temporizador de estudio por materia, con racha, nivel y XP.
\* \*\*Estadísticas:\*\* gráficos SVG de actividad y mapa de calor de sesiones.
\* \*\*Links y tareas:\*\* accesos rápidos por materia y lista de pendientes.
\* \*\*Repaso con IA:\*\* resumen, quiz, ejercicios y chat libre sobre el material de cada materia.
\* \*\*Importador de cronogramas:\*\* subís el PDF del cronograma y la IA arma las unidades y las fechas de parcial.

## Stack

|Capa|Tecnología|
|-|-|
|Lenguajes|HTML5, CSS3, JavaScript vanilla (ES6+)|
|UI|CSS propio con variables, tema oscuro, SVG inline, fuentes Inter y JetBrains Mono|
|PDFs|\[PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 por CDN|
|Persistencia|`localStorage` (estado y key de IA) e IndexedDB (archivos PDF)|
|IA|API de \[Groq](https://groq.com) con `llama-3.3-70b-versatile`, llamada directo desde el navegador con `fetch`|

No hay `package.json`, bundler ni servidor.

## Arquitectura

\* \*\*Estado global\*\* en un objeto `S`, que se modifica con `ss()`, `ssS()` y `ssIA()` y se persiste con `save()`.
\* \*\*Un módulo, una función:\*\* cada pantalla se construye con una función `mkNombre()` (`mkHome`, `mkMaterias`, `mkCrono`, `mkIa`, etc.).
\* \*\*Router\*\* en `mkContent()`, que elige el módulo activo, y `render()` que redibuja.
\* \*\*PDFs en IndexedDB:\*\* los archivos se guardan fuera de `localStorage` para no pasar su límite de tamaño.
\* \*\*PDF a texto antes de la IA:\*\* el texto se extrae en el navegador con PDF.js y recién ahí se manda al modelo.

## Decisiones de diseño

\* \*\*Un solo archivo, sin framework.\*\* A esta escala un framework sumaba un paso de build y complejidad sin dar nada a cambio.
\* \*\*Sin backend.\*\* La app funciona sin depender de logins del campus ni de servidores propios, y no tiene costos de infraestructura.
\* \*\*La carga manual es parte del diseño.\*\* El usuario carga unidades, PDFs y fechas una vez y después tiene una herramienta rápida y predecible. La IA asiste, no reemplaza esa carga.
\* \*\*La key de IA vive en el cliente.\*\* Se guarda en el `localStorage` de cada navegador y nunca está en el código ni en el repo. Es un compromiso aceptado: con la cuota gratuita de Groq, una key expuesta tiene poco impacto. Para un despliegue real, la solución correcta es un proxy serverless que guarde la key como variable de entorno.

## Limitaciones conocidas

\* Los datos viven solo en el navegador. El backup en JSON exporta el estado, pero no incluye los PDFs (IndexedDB) ni la key de IA.
\* El importador de cronogramas necesita que el PDF tenga texto seleccionable; no hace OCR de imágenes escaneadas.
\* Depende de CDN para PDF.js y las fuentes, así que necesita conexión.


