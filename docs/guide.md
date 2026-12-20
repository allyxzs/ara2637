# ARA 2637 — Earth Cartographer · Snow: detailed usage guide

## English

### What this agent is for
ARA 2637 is a local-first, trilingual (EN/PT/ES) earth & climate agent page themed on **Snow** and voiced as an **Earth Cartographer**. A cartographer reads terrain the way others read text: contour lines, aspect, elevation and drainage tell you where snow accumulates, where wind scours it away, and where meltwater will go. This page supports that reading with two field calculators — wind chill for exposed places on the map, and snow water equivalent for the water stored in a mapped snowpack — so you can annotate a route, a catchment or a study area with numbers instead of guesses. It runs entirely in your browser from one `index.html`, with no account, tracking or network call, ideal beside a paper map or offline in the field.

### Opening the page
Open the published GitHub Pages site, or download the repository and open `index.html` in any modern browser. No build step or install. Switch language (EN / PT / ES) in the header; the choice is stored locally and every label, hint and result is translated.

### The tools, one by one
1. **Wind chill estimator.** Enter air temperature (°C) and wind speed (km/h) for a specific point — a col, a ridge, a lakeshore. The felt temperature tells you how that point will treat a person standing there. Cartographers use it to mark exposure classes on a winter route map: sheltered valley floor, breezy shoulder, severe ridge crest.
2. **Snow water equivalent (SWE).** Enter snow depth (cm) and density for a mapped area. The millimetres of liquid water let you compare catchments fairly: a shallow, dense coastal pack can store as much water as a deep, fluffy continental one. Multiply SWE by area to estimate stored volume for a basin.
3. **Guided checks.** Prompts ask where on the terrain the measurement came from — drift, scoured slope, shaded hollow — because a single depth never represents a whole hillside. Each check pushes you to sample across aspects before averaging.

### A recommended workflow
- **Before drawing:** list the terrain units on your map (valley, north slope, south slope, ridge, plateau) and estimate depth and wind for each.
- **Annotate:** run both tools per unit; write felt temperature and SWE into the map margin with the date and assumed density.
- **Compare:** contrast north- vs south-facing slopes; the SWE gap explains where spring streams will run longest.
- **Update:** revisit after storms or warm spells; a dated series of annotations becomes a snow diary for that place.

### Cartographic honesty
A calculator gives point estimates; a map implies coverage. Never colour a whole slope from one measurement without saying so. Note aspect, elevation, date and density assumptions on the map itself. This page aids interpretation — it is not a survey, a forecast or avalanche advice.

### Your data
Inputs and language stay in local browser storage; nothing is uploaded. Clearing site data resets defaults.

### Troubleshooting
- *Wind in m/s?* Multiply by 3.6 for km/h.
- *SWE volume looks huge:* check units — SWE in mm over 1 km² equals 1,000 m³ per millimetre.
- *Felt temperature equals air temperature:* normal in calm or warm air.

### Verifying the project
Run `node tests/run.mjs` (Node 20); tests check trilingual strings, snow tools and the banner reference.

---

## Português (pt-BR)

### Para que serve este agente
O ARA 2637 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES), com tema **Neve** e voz de **Cartógrafo da Terra**. Um cartógrafo lê o terreno como outros leem texto: curvas de nível, orientação da encosta, altitude e drenagem dizem onde a neve se acumula, onde o vento a remove e para onde a água do degelo vai. Esta página apoia essa leitura com duas calculadoras de campo — sensação térmica pelo vento para lugares expostos do mapa e equivalente em água da neve para a água guardada num manto mapeado — para anotar uma rota, uma bacia ou uma área de estudo com números, não palpites. Roda inteiramente no navegador a partir de um `index.html`, sem conta, rastreamento ou rede, ideal ao lado de um mapa de papel ou offline em campo.

### Abrindo a página
Abra o site publicado no GitHub Pages ou baixe o repositório e abra `index.html` em qualquer navegador moderno. Sem build ou instalação. Troque o idioma (EN / PT / ES) no cabeçalho; a escolha fica guardada localmente e cada rótulo, dica e resultado é traduzido.

### As ferramentas, uma a uma
1. **Estimador de sensação térmica pelo vento.** Informe temperatura do ar (°C) e vento (km/h) para um ponto específico — um colo, uma crista, a margem de um lago. A temperatura sentida diz como aquele ponto tratará quem estiver ali. Cartógrafos usam isso para marcar classes de exposição num mapa de rota de inverno: fundo de vale abrigado, ombro ventoso, crista severa.
2. **Equivalente em água da neve (SWE).** Informe profundidade (cm) e densidade para uma área mapeada. Os milímetros de água líquida permitem comparar bacias com justiça: um manto costeiro raso e denso pode guardar tanta água quanto um continental profundo e fofo. Multiplique o SWE pela área para estimar o volume guardado numa bacia.
3. **Verificações guiadas.** Perguntas indagam de onde no terreno veio a medição — acumulação, encosta varrida pelo vento, depressão sombreada — porque uma única profundidade nunca representa uma encosta inteira. Cada verificação incentiva amostrar várias orientações antes de tirar a média.

### Fluxo recomendado
- **Antes de desenhar:** liste as unidades de terreno do mapa (vale, encosta norte, encosta sul, crista, planalto) e estime profundidade e vento de cada uma.
- **Anote:** rode as duas ferramentas por unidade; escreva temperatura sentida e SWE na margem do mapa, com data e densidade assumida.
- **Compare:** contraste encostas voltadas ao norte e ao sul; a diferença de SWE explica onde os riachos de primavera correrão por mais tempo.
- **Atualize:** revisite após tempestades ou períodos quentes; uma série datada de anotações vira um diário de neve daquele lugar.

### Honestidade cartográfica
Uma calculadora dá estimativas pontuais; um mapa implica cobertura. Nunca pinte uma encosta inteira a partir de uma medição sem dizer isso. Anote orientação, altitude, data e densidade no próprio mapa. Esta página ajuda a interpretar — não é levantamento, previsão ou orientação sobre avalanches.

### Seus dados
Entradas e idioma ficam no armazenamento local; nada é enviado. Limpar os dados do site restaura os padrões.

### Solução de problemas
- *Vento em m/s?* Multiplique por 3,6 para km/h.
- *Volume de SWE enorme?* Confira as unidades — SWE em mm sobre 1 km² equivale a 1.000 m³ por milímetro.
- *Temperatura sentida igual à do ar:* normal com calma ou calor.

### Verificando o projeto
Execute `node tests/run.mjs` (Node 20); os testes conferem strings trilíngues, ferramentas de neve e o banner.

---

## Español

### Para qué sirve este agente
ARA 2637 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES), con tema **Nieve** y voz de **Cartógrafo de la Tierra**. Un cartógrafo lee el terreno como otros leen texto: curvas de nivel, orientación de la ladera, altitud y drenaje dicen dónde se acumula la nieve, dónde el viento la barre y adónde irá el agua de deshielo. Esta página apoya esa lectura con dos calculadoras de campo — sensación térmica por viento para lugares expuestos del mapa y equivalente en agua de la nieve para el agua guardada en un manto mapeado — para anotar una ruta, una cuenca o un área de estudio con números, no conjeturas. Funciona por completo en el navegador desde un `index.html`, sin cuenta, rastreo ni red, ideal junto a un mapa de papel o sin conexión en el campo.

### Abrir la página
Abre el sitio publicado en GitHub Pages o descarga el repositorio y abre `index.html` en cualquier navegador moderno. Sin compilación ni instalación. Cambia el idioma (EN / PT / ES) en el encabezado; la elección se guarda localmente y cada etiqueta, ayuda y resultado está traducido.

### Las herramientas, una a una
1. **Estimador de sensación térmica por viento.** Ingresa temperatura del aire (°C) y viento (km/h) para un punto concreto — un collado, una cresta, la orilla de un lago. La temperatura sentida dice cómo tratará ese punto a quien esté allí. Los cartógrafos lo usan para marcar clases de exposición en un mapa de ruta invernal: fondo de valle resguardado, hombro ventoso, cresta severa.
2. **Equivalente en agua de la nieve (SWE).** Ingresa profundidad (cm) y densidad para un área mapeada. Los milímetros de agua líquida permiten comparar cuencas con justicia: un manto costero somero y denso puede guardar tanta agua como uno continental profundo y suelto. Multiplica el SWE por el área para estimar el volumen guardado en una cuenca.
3. **Comprobaciones guiadas.** Preguntas indagan de dónde del terreno vino la medición — acumulación, ladera barrida por el viento, hondonada sombreada — porque una sola profundidad nunca representa una ladera entera. Cada comprobación anima a muestrear varias orientaciones antes de promediar.

### Flujo recomendado
- **Antes de dibujar:** lista las unidades de terreno del mapa (valle, ladera norte, ladera sur, cresta, meseta) y estima profundidad y viento de cada una.
- **Anota:** ejecuta ambas herramientas por unidad; escribe temperatura sentida y SWE en el margen del mapa, con fecha y densidad supuesta.
- **Compara:** contrasta laderas orientadas al norte y al sur; la diferencia de SWE explica dónde correrán más tiempo los arroyos de primavera.
- **Actualiza:** revisita tras tormentas o periodos cálidos; una serie fechada de anotaciones se vuelve un diario de nieve de ese lugar.

### Honestidad cartográfica
Una calculadora da estimaciones puntuales; un mapa implica cobertura. Nunca colorees una ladera entera desde una medición sin decirlo. Anota orientación, altitud, fecha y densidad en el propio mapa. Esta página ayuda a interpretar: no es un levantamiento, un pronóstico ni orientación sobre avalanchas.

### Tus datos
Las entradas y el idioma quedan en el almacenamiento local; nada se sube. Borrar los datos del sitio restaura los valores por defecto.

### Solución de problemas
- *¿Viento en m/s?* Multiplica por 3,6 para km/h.
- *¿Volumen de SWE enorme?* Revisa las unidades: SWE en mm sobre 1 km² equivale a 1.000 m³ por milímetro.
- *Temperatura sentida igual a la del aire:* normal con calma o calor.

### Verificar el proyecto
Ejecuta `node tests/run.mjs` (Node 20); las pruebas comprueban cadenas trilingües, herramientas de nieve y el banner.
