[index.html](https://github.com/user-attachments/files/35924521/index.html)

# qr-animales-
animales y caracteristicas 
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>15 QR Educativos de Animales</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
  <style>
    :root {
      --bg: #f3f6f4;
      --card: #ffffff;
      --primary: #1b6b46;
      --primary-hover: #145235;
      --secondary: #2563eb;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); padding-bottom: 40px; }
    header {
      background: linear-gradient(135deg, #145235, #1e7e52);
      color: white;
      padding: 24px 16px;
      text-align: center;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    header h1 { font-size: 1.5rem; margin-bottom: 6px; }
    header p { font-size: 0.92rem; opacity: 0.92; max-width: 600px; margin: 0 auto 16px; }
    .top-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
      max-width: 600px;
      margin: 0 auto;
    }
    .btn {
      border: none;
      border-radius: 10px;
      padding: 12px 18px;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: transform 0.1s, background 0.2s;
    }
    .btn:active { transform: scale(0.98); }
    .btn-zip { background: #fbbf24; color: #1e293b; width: 100%; max-width: 320px; }
    .btn-zip:hover { background: #f59e0b; }
    .btn-download { background: var(--primary); color: white; width: 100%; }
    .btn-download:hover { background: var(--primary-hover); }
    .btn-text { background: #f1f5f9; color: var(--text); width: 100%; margin-top: 8px; font-size: 0.85rem; padding: 9px; }
    .search-box {
      max-width: 1100px;
      margin: 18px auto 0;
      padding: 0 16px;
    }
    .search-box input {
      width: 100%;
      padding: 12px 16px;
      border-radius: 10px;
      border: 1px solid var(--border);
      font-size: 1rem;
      outline: none;
      background: white;
    }
    .search-box input:focus { border-color: var(--primary); }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
      gap: 18px;
      max-width: 1100px;
      margin: 18px auto 0;
      padding: 0 16px;
    }
    .card {
      background: var(--card);
      border-radius: 16px;
      padding: 18px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
      border: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
    }
    .badge {
      background: #dcfce7;
      color: #166534;
      font-size: 0.78rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 8px;
    }
    .card h2 { font-size: 1.2rem; margin-bottom: 12px; }
    .qr-wrapper {
      background: white;
      padding: 14px;
      border-radius: 12px;
      border: 1px solid var(--border);
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .qr-wrapper img, .qr-wrapper canvas {
      width: 220px !important;
      height: 220px !important;
      display: block;
    }
    .char-count { font-size: 0.78rem; color: var(--muted); margin-bottom: 12px; }
    .preview-text {
      display: none;
      text-align: left;
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px;
      font-size: 0.84rem;
      line-height: 1.45;
      white-space: pre-wrap;
      max-height: 240px;
      overflow-y: auto;
      margin-top: 10px;
      width: 100%;
    }
    .preview-text.open { display: block; }
    footer { text-align: center; color: var(--muted); font-size: 0.85rem; margin-top: 32px; padding: 0 16px; }
  </style>
</head>
<body>

<header>
  <h1>🐾 Códigos QR de los 15 Animales</h1>
  <p>Cada código QR contiene la información completa del animal y funciona sin internet al escanearse.</p>
  <div class="top-actions">
    <button class="btn btn-zip" id="btnZip" onclick="descargarTodosZIP()">📦 Descargar los 15 QR juntos (.ZIP)</button>
  </div>
</header>

<div class="search-box">
  <input type="text" id="buscador" placeholder="🔍 Buscar animal (ej. Ballena, Águila, Perro...)" oninput="filtrarAnimales()">
</div>

<main class="grid" id="gridAnimales"></main>

<footer>
  Los códigos QR se generan en alta resolución (900×900 px) con margen blanco incluido para impresión nítida.
</footer>

<script>
const animales = [
  {
    id: "01",
    nombre: "EL CABALLO",
    emoji: "🐴",
    archivo: "01-El-Caballo.png",
    texto: `🐴 EL CABALLO

*1. Tamaño y cuánto mide*
- Mide de *1.40 metros a 1.80 metros* de alto, desde el piso hasta su lomo
- Pesa de *400 a 800 kilos*, como 5 o 6 personas juntas
- Vive de *25 a 30 años*

*2. ¿De qué se alimenta?*
Es herbívoro, solo come plantas:
- Pasto y hierba
- Heno (pasto seco)
- Zanahoria y manzana, que le encantan
- Avena y maíz
Toma mucha agua, como 30 litros al día.

*3. ¿Dónde es su hábitat?*
- Antes vivía libre en las pampas, montes y praderas de todo el mundo
- Ahora casi todos viven en chacras, establos y campos con las personas
- Le gusta el lugar abierto, con pasto y espacio para correr

*4. ¿Cómo es su reproducción?*
- La mamá se llama *yegua* y el papá *caballo o semental*
- La yegua está embarazada *11 meses*, casi un año
- Solo tiene *1 potrillo* por vez
- El potrillo al nacer ya puede pararse a la hora y caminar
- A los 6 meses ya deja de tomar leche de su mamá

*5. ¿Cómo es su evolución?*
- Hace millones de años el caballo era chiquitito, como un perrito, y tenía dedos en vez de cascos
- Con el tiempo se hizo más grande, sus patas se hicieron largas para correr rápido y huir de los animales que lo querían comer
- Ahora tiene un solo casco grande en cada pata, por eso corre tan rápido

*6. Sus características*
- Tiene 4 patas largas y fuertes
- Tiene crin, que es el pelo largo de su cuello, y cola larga
- Tiene orejas que se mueven para escuchar todo
- Tiene muy buena memoria, se acuerda de las personas y los lugares
- Es muy noble, le gusta estar con otros caballos, no le gusta estar solo
- Duerme parado, ¿puedes creerlo? Y solo duerme echado cuando se siente seguro

*7. Dato curioso*
- El caballo puede correr hasta *70 km por hora*
- Cuando mueve sus orejas, te está diciendo cómo se siente, si está feliz o molesto
- Es uno de los animales que más ayuda al ser humano, desde hace 5,000 años nos lleva, nos ayuda en la chacra y en la guerra de antes`
  },
  {
    id: "02",
    nombre: "LA BALLENA",
    emoji: "🐋",
    archivo: "02-La-Ballena.png",
    texto: `🐋 LA BALLENA

*1. Tamaño y cuánto mide*
- Es *el animal más grande del mundo*, más grande que cualquier dinosaurio
- La ballena azul mide de *25 a 30 metros*, como 3 buses juntos
- Pesa de *100,000 a 200,000 kilos*, como 30 elefantes juntos
- Vive de *70 a 90 años*, algunas viven más de 100 años

*2. ¿De qué se alimenta?*
Depende de la ballena, pero la ballena azul, la más grande, come animalitos bien chiquititos:
- Come *krill*, que son como camaroncitos chiquitos, rosados
- Come hasta *4,000 kilos de krill al día*, ¡un montón!
- Otras ballenas comen pescados, calamares y pulpos
- No tiene dientes grandes, tiene unas barbas en su boca que le sirven para colar el agua y quedarse con la comida

*3. ¿Dónde es su hábitat?*
- Vive en *todos los océanos del mundo*, en el mar
- Le gusta el agua fría, pero viaja a agua calientita para tener a sus bebés
- En Perú, las ballenas pasan por Piura y Tumbes, por eso la gente va a verlas

*4. ¿Cómo es su reproducción?*
- La mamá está embarazada de *10 a 12 meses*
- Tiene solo *1 ballenato* por vez
- El ballenato nace en el agua, y su mamá lo empuja para que suba a respirar
- El bebé toma leche de su mamá por 6 meses a 1 año
- El bebé nace ya grande, mide como 7 metros, ¡como un carro!

*5. ¿Cómo es su evolución?*
- Esto es lo más loco: ¡La ballena antes caminaba en la tierra!
- Hace millones de años, era un animal con 4 patas que vivía en la orilla del mar
- Poco a poco se fue metiendo más y más al agua, sus patas se hicieron aletas y su cuerpo se hizo grande para nadar
- Por eso la ballena todavía respira aire como nosotros, no respira bajo el agua como los peces

*6. Sus características*
- No es un pez, es un *mamífero*, como nosotros
- Respira por un huequito que tiene arriba de su cabeza, que se llama *espiráculo*, y cuando bota el aire sale un chorro de agua, ¡como una fuente!
- Tiene la piel lisa y gruesa
- Tiene una aleta en su cola bien fuerte para nadar
- Se comunica cantando, su canto se escucha a miles de kilómetros en el mar
- Duerme con la mitad de su cerebro despierto, para no olvidarse de subir a respirar

*7. Dato curioso*
- El corazón de la ballena azul es del tamaño de un carro chiquito
- Su lengua pesa como un elefante
- Su canto es el sonido más fuerte de todos los animales, se escucha desde muy, muy lejos
- La ballena es bien buena, ayuda a otros animales y nunca ataca a las personas`
  },
  {
    id: "03",
    nombre: "LA JIRAFA",
    emoji: "🦒",
    archivo: "03-La-Jirafa.png",
    texto: `🦒 LA JIRAFA

*1. Tamaño y cuánto mide*
- Es *el animal más alto del mundo*
- Mide de *4.5 a 6 metros* de alto, como un edificio de 2 pisos
- Solo su cuello mide como *2 metros*
- Pesa de *800 a 1,200 kilos*
- Vive de *20 a 25 años*

*2. ¿De qué se alimenta?*
Es herbívora, solo come plantas:
- Le encantan las *hojas de acacia*, que son los árboles altos que otros animales no alcanzan
- Come hojas, flores y frutitas de los árboles
- Come hasta *30 kilos de hojas al día*
- Con su lengua larga, que mide *50 cm*, saca las hojas sin pincharse con las espinas
- Casi no toma agua, saca el agua de las hojas que come

*3. ¿Dónde es su hábitat?*
- Vive en *África*, en las sabanas, que son pampas grandes con árboles altos y mucho pasto
- Le gusta el lugar caliente, con espacio para caminar
- Vive en grupo con otras jirafas, se llama manada

*4. ¿Cómo es su reproducción?*
- La mamá está embarazada de *15 meses*, ¡más de un año!
- Tiene solo *1 jirafita* por vez
- La jirafita nace parada, se cae de casi 2 metros de alto al nacer, pero no le pasa nada
- Al nacer ya mide *1.80 metros*, como una persona alta
- A la hora de nacer ya puede pararse y caminar
- Toma leche de su mamá por 1 año

*5. ¿Cómo es su evolución?*
- Hace millones de años, la jirafa tenía el cuello cortito, como un venado
- Con el tiempo, las jirafas que tenían el cuello más largo podían comer las hojas de arriba, que nadie más alcanzaba
- Así, poco a poco, su cuello se fue haciendo más y más largo, hasta como lo vemos ahora
- Sus patas también se hicieron largas para alcanzar lo alto

*6. Sus características*
- Tiene manchas marrones en todo su cuerpo, y cada jirafa tiene manchas diferentes, como nuestras huellas
- Tiene 2 cuernitos chiquitos en la cabeza, que se llaman osiconos
- Tiene las patas bien largas, por eso corre hasta *60 km por hora*
- Tiene el corazón bien grande y fuerte, para subir la sangre hasta su cabeza tan alta
- Duerme muy poquito, solo *30 minutos al día*, y a veces duerme parada
- Es bien tranquila y curiosa, le gusta mirar todo

*7. Dato curioso*
- Su lengua es de color *morado o azul*, para que no se queme con el sol cuando saca las hojas
- Cuando se pelea con otra jirafa, se pegan con el cuello, como si pelearan con cuellos, ¡se llama "necking"!
- Aunque tiene el cuello larguísimo, tiene solo *7 huesos en el cuello*, igual que nosotros, solo que cada hueso es bien grande`
  },
  {
    id: "04",
    nombre: "EL ELEFANTE",
    emoji: "🐘",
    archivo: "04-El-Elefante.png",
    texto: `🐘 EL ELEFANTE

*1. Tamaño y cuánto mide*
- Es *el animal más grande que camina en la tierra*
- Mide de *2.5 a 4 metros* de alto, como una casa chiquita
- Pesa de *4,000 a 7,000 kilos*, como 100 personas juntas
- Vive de *60 a 70 años*, como una abuelita

*2. ¿De qué se alimenta?*
Es herbívoro, solo come plantas:
- Come pasto, hojas, raíces, frutas y corteza de árbol
- Come hasta *200 kilos al día*, ¡un montón!
- Toma de *100 a 200 litros de agua al día*, como una tina llena
- Le encanta el plátano y la caña

*3. ¿Dónde es su hábitat?*
- Vive en *África y Asia*, en la selva, sabanas y pampas
- Le gusta el lugar con mucho pasto, árboles y agua, porque le encanta bañarse
- Vive en grupo con su familia, que se llama manada, y la jefa es la abuelita elefante

*4. ¿Cómo es su reproducción?*
- La mamá está embarazada de *22 meses*, ¡casi 2 años! Es el embarazo más largo de todos los animales
- Tiene solo *1 elefantito* por vez
- El elefantito nace pesando *100 kilos*, como una persona bien gordita
- Toma leche de su mamá por 2 años
- Toda la familia lo cuida, sus tías y hermanas lo protegen

*5. ¿Cómo es su evolución?*
- Hace millones de años, el elefante era chiquito y vivía en el agua, como un hipopótamo chiquito
- Con el tiempo se hizo más grande, su nariz se hizo larga y se convirtió en su trompa
- Sus dientes se hicieron grandes y se convirtieron en colmillos
- Antes había mamuts, que eran como elefantes con mucho pelo, pero ya no existen

*6. Sus características*
- Tiene una *trompa* larga y fuerte, con ella agarra comida, toma agua, se baña, abraza y saluda
- Tiene orejas grandes, como abanicos, para escuchar y para refrescarse del calor
- Tiene colmillos blancos, que son sus dientes grandes
- Tiene la piel gruesa y arrugadita, como de abuelito
- Tiene muy buena memoria, se acuerda de todo, de dónde hay agua y de quién lo trató bien o mal
- Es bien inteligente, sabe usar palitos para rascarse y se reconoce en el espejo
- Es bien cariñoso, llora cuando está triste y se pone feliz cuando ve a su familia

*7. Dato curioso*
- Con su trompa puede agarrar hasta una monedita chiquita, pero también puede tumbar un árbol
- Se comunica con sonidos que nosotros no podemos escuchar, que viajan por el suelo
- Cuando un elefante muere, toda su familia se pone triste y lo visita, como si lo recordara
- Le tiene miedo a las abejas, aunque es tan grande, ¡las abejas lo hacen correr!`
  },
  {
    id: "05",
    nombre: "LA SERPIENTE",
    emoji: "🐍",
    archivo: "05-La-Serpiente.png",
    texto: `🐍 LA SERPIENTE

*1. Tamaño y cuánto mide*
- Hay chiquitas y bien grandes
- La más chiquita mide solo *10 cm*, como tu dedo
- La más grande, la anaconda, mide hasta *9 metros*, como un bus largo
- Pesa de *1 kilo a 250 kilos*, depende de cuál sea
- Vive de *10 a 30 años*, algunas viven más

*2. ¿De qué se alimenta?*
Es carnívora, solo come carne:
- Come ratones, ranas, pájaros, huevos, peces y conejos
- Las grandes comen venados y hasta caimanes chiquitos
- No mastica, *se traga su comida entera*
- Puede pasar *semanas o meses sin comer*, después de comer bien
- Su mandíbula se abre bien grande para tragar animales más gordos que ella

*3. ¿Dónde es su hábitat?*
- Vive en *casi todo el mundo*, menos donde hace mucho frío como en la Antártida
- Vive en la selva, en el desierto, en el campo, en el agua y hasta en tu jardín
- En Perú hay hartas en la selva
- Le gusta el lugar caliente, con escondites, piedras, árboles y agua

*4. ¿Cómo es su reproducción?*
- La mayoría pone *huevos*, de 5 a 30 huevitos
- Los deja en un lugar calientito y se va, no los cuida mucho
- Otras, como la anaconda, tienen a sus bebés *vivos*, no ponen huevos
- Las bebés nacen ya solas, y desde chiquitas ya saben cazar
- No toman leche de su mamá como nosotros

*5. ¿Cómo es su evolución?*
- Hace millones de años, la serpiente *tenía patas*, como un lagarto
- Con el tiempo, dejó de usar sus patas porque se arrastraba mejor por lugares chiquitos
- Sus patas desaparecieron y su cuerpo se hizo largo y flexible
- Por eso ahora algunas serpientes todavía tienen huesitos chiquitos adentro, donde antes tenían patas

*6. Sus características*
- No tiene patas, se arrastra con su pancita y sus músculos
- Tiene la piel con escamas, y *cambia su piel* cuando le queda chiquita, como cuando cambias de ropa
- No tiene párpados, por eso siempre parece que está mirando, duerme con los ojos abiertos
- Saca su lengua para oler, con la lengua huele el aire
- No escucha como nosotros, siente las vibraciones del suelo con su cuerpo
- Algunas tienen veneno para cazar, otras aprietan fuerte a su comida, como la boa
- Es bien tranquila, solo muerde si se asusta o tiene hambre

*7. Dato curioso*
- Puede abrir su boca hasta *150 grados*, bien grande, para tragar cosas enormes
- La serpiente más venenosa del mundo es la taipán, pero vive lejos, en Australia
- No es mala, nos ayuda a comer los ratones que se comen nuestras comidas
- Su corazón puede moverse dentro de su cuerpo cuando se traga algo grande, para que no se aplaste`
  },
  {
    id: "06",
    nombre: "EL MURCIÉLAGO",
    emoji: "🦇",
    archivo: "06-El-Murcielago.png",
    texto: `🦇 EL MURCIÉLAGO

*1. Tamaño y cuánto mide*
- Es el *único mamífero que puede volar de verdad*
- El más chiquito mide solo *3 cm*, como una moneda
- El más grande, el zorro volador, mide hasta *1.5 metros* con sus alas abiertas
- Pesa de *2 gramos a 1 kilo*, depende de cuál sea
- Vive de *10 a 30 años*, algunos viven hasta 40 años, ¡un montón para ser tan chiquito!

*2. ¿De qué se alimenta?*
Depende del murciélago:
- La mayoría come *insectos*, como zancudos, polillas y moscas, come hasta 1,000 en una noche
- Otros comen *frutas*, como plátano, mango y guayaba
- Otros toman *néctar de flores*, como los colibríes
- Solo 3 tipos toman *sangre* de animalitos, y son bien poquitos, viven en América

*3. ¿Dónde es su hábitat?*
- Vive en *todo el mundo*, menos donde hace mucho frío
- Vive en cuevas, árboles huecos, casas viejas, techos y debajo de puentes
- Le gusta el lugar oscuro y tranquilo para dormir de día
- En Perú hay hartos murciélagos en la selva y en la costa

*4. ¿Cómo es su reproducción?*
- La mamá está embarazada de *2 a 6 meses*
- Tiene solo *1 bebé* por vez, a veces 2
- El bebé nace sin pelo y con los ojos cerrados
- La mamá lo lleva pegado a su pancita cuando vuela
- Toma leche de su mamá por 1 o 2 meses, hasta que aprende a volar
- La mamá conoce a su bebé por su olor y su llanto, entre miles de bebés

*5. ¿Cómo es su evolución?*
- Hace millones de años, el murciélago era como un ratoncito que saltaba de árbol en árbol
- Poco a poco, sus brazos se hicieron largos y entre sus dedos le salió una piel, como una capa
- Esa piel se convirtió en sus *alas*
- Así aprendió a volar, y se hizo el único animal con pelo que vuela

*6. Sus características*
- Tiene alas, pero no son como las de los pájaros, son sus brazos con piel
- Duerme *colgado de cabeza*, con sus patitas agarradas del techo
- De noche sale a volar, de día duerme, por eso le dicen animal nocturno
- Tiene *ecolocalización*, o sea, grita bien fuerte, un grito que nosotros no escuchamos, y ese grito rebota en las cosas y así sabe dónde está todo, aunque esté a oscuras
- Tiene orejas bien grandes para escuchar ese rebote
- Tiene muy buena memoria, se acuerda dónde hay fruta y dónde está su casa
- Es bien limpio, se baña lamiéndose como los gatos

*7. Dato curioso*
- Un solo murciélago puede comer *1,000 zancudos en una noche*, por eso nos ayuda a que no nos piquen tanto
- Los murciélagos que comen fruta ayudan a sembrar árboles, porque cuando hacen popó, salen las semillitas y nacen plantitas nuevas
- Sin los murciélagos, no tendríamos chocolate, porque ellos polinizan la flor del cacao
- Aunque la gente le tiene miedo, el murciélago casi nunca ataca a las personas, es más bien tímido`
  },
  {
    id: "07",
    nombre: "EL PINGÜINO",
    emoji: "🐧",
    archivo: "07-El-Pinguino.png",
    texto: `🐧 EL PINGÜINO

*1. Tamaño y cuánto mide*
- Hay chiquitos y grandes
- El más chiquito, el pingüino azul, mide solo *30 cm*, como una regla grande
- El más grande, el pingüino emperador, mide hasta *1.20 metros*, como un niño de 8 años
- Pesa de *1 kilo a 40 kilos*
- Vive de *15 a 20 años*, el emperador puede vivir hasta 50 años

*2. ¿De qué se alimenta?*
Es carnívoro, come cosas del mar:
- Come *pescados, calamares y krill*, que son camaroncitos chiquitos
- Para comer, se mete al agua y nada bien rápido para atraparlos
- Puede comer hasta *2 kilos de pescado al día*
- No toma agua dulce, toma agua salada del mar y su cuerpo la limpia solito

*3. ¿Dónde es su hábitat?*
- Vive en el *hemisferio sur*, donde hace frío
- Vive en la Antártida, en Chile, Argentina, Sudáfrica, Australia y Nueva Zelanda
- En Perú, tenemos el *pingüino de Humboldt*, que vive en la costa, en Paracas y en Ica
- Le gusta el lugar frío, con hielo, rocas y mar cerca

*4. ¿Cómo es su reproducción?*
- La mamá pone *1 o 2 huevitos*
- El papá y la mamá se turnan para cuidar el huevo, lo ponen sobre sus patitas para que no se enfríe
- El huevo se rompe a los *2 meses*
- El bebé nace con plumitas grises y bien gordito
- Papá y mamá le dan comida en su boca, pescado ya masticado
- A los 2 meses, el bebé ya puede ir al agua solito

*5. ¿Cómo es su evolución?*
- Hace millones de años, el pingüino *sí podía volar*, como un pájaro normal
- Pero con el tiempo, sus alas se hicieron chiquitas y duras, y se convirtieron en *aletas* para nadar
- Su cuerpo se hizo gordito y con mucha grasa para aguantar el frío
- Por eso ahora no vuela en el aire, pero *vuela en el agua*, nada bien rápido como si volara

*6. Sus características*
- Es un *ave*, aunque no vuela, tiene plumas
- Camina derechito y despacito, como si fuera un señorito
- Cuando quiere ir rápido en el hielo, se tira de pancita y se resbala, ¡como si fuera un tobogán!
- Tiene plumas bien pegaditas y una grasita abajo que lo abriga del frío
- Es bien bueno nadando, nada hasta *40 km por hora*
- Puede estar bajo el agua *20 minutos* sin respirar
- Vive en grupo bien grande, que se llama colonia, a veces de miles de pingüinos, para darse calor

*7. Dato curioso*
- El pingüino emperador es el papá más bueno del mundo: cuida el huevo *2 meses sin comer nada*, en el frío, con viento y nieve, parado, sin moverse
- Los pingüinos se enamoran para toda la vida, buscan a su misma parejita cada año
- Cuando se quieren, se regalan piedritas, como si fuera un anillo
- Su traje blanco y negro no es por bonito, es para esconderse: desde arriba se ve negro como el mar, y desde abajo se ve blanco como el hielo`
  },
  {
    id: "08",
    nombre: "EL COCODRILO",
    emoji: "🐊",
    archivo: "08-El-Cocodrilo.png",
    texto: `🐊 EL COCODRILO

*1. Tamaño y cuánto mide*
- Es uno de los reptiles más grandes del mundo
- Mide de *2 a 6 metros*, como 2 carros juntos
- El más grande, el cocodrilo de agua salada, puede medir hasta *7 metros*
- Pesa de *200 a 1,000 kilos*, como un carro chiquito
- Vive de *70 a 100 años*, ¡vive más que las personas!

*2. ¿De qué se alimenta?*
Es carnívoro, come carne:
- Come *peces, ranas, pájaros, tortugas y animales* que van a tomar agua
- Los grandes comen venados, cerdos, búfalos y hasta tiburones chiquitos
- No mastica, *muerde y traga pedazos grandes*
- Puede pasar *meses sin comer*, porque guarda la energía
- Cuando caza, se queda quieto como un tronco y ¡pum! salta bien rápido

*3. ¿Dónde es su hábitat?*
- Vive en lugares calientes, en *ríos, lagos, pantanos y manglares*
- Vive en África, Asia, Australia y América
- En Perú, vive en la selva y en Tumbes, se llama caimán o lagarto
- Le gusta el lugar con agua y sol, porque le gusta tomar sol para calentarse

*4. ¿Cómo es su reproducción?*
- La mamá pone de *20 a 80 huevitos* en un nido de hojas y tierra
- Los huevitos se quedan calientitos por *2 a 3 meses*
- La mamá los cuida y cuando nacen, los lleva en su boca hasta el agua, con mucho cuidado
- Los bebés nacen chiquitos, miden solo *20 cm*
- La mamá los cuida por 1 año, hasta que ya saben cazar solitos
- Si la temperatura del nido es caliente, nacen machitos, y si es fría, nacen hembritas, ¡qué loco!

*5. ¿Cómo es su evolución?*
- El cocodrilo es bien, bien antiguo, *vivía cuando vivían los dinosaurios*, hace más de 200 millones de años
- Antes era más grande y vivía en el mar
- Con el tiempo se hizo más chiquito, pero casi no cambió, porque su cuerpo ya era perfecto para cazar
- Por eso le dicen *fósil viviente*, porque es igualito a como era hace millones de años

*6. Sus características*
- Tiene la piel dura, con escamas como una armadura, que lo protege
- Tiene *80 dientes*, y cuando se le cae uno, le sale otro nuevo, ¡toda su vida!
- Tiene los ojos y la nariz arriba de su cabeza, para poder ver y respirar aunque esté casi todo bajo el agua
- Puede correr en tierra hasta *17 km por hora*, por poquito rato
- En el agua nada bien rápido, hasta *30 km por hora*
- Puede estar bajo el agua *1 hora* sin respirar
- Tiene la mordida más fuerte de todos los animales

*7. Dato curioso*
- El cocodrilo *llora* cuando come, por eso la gente dice "lágrimas de cocodrilo", pero no es porque esté triste, es porque sus ojitos botan agua cuando aprieta su mandíbula
- No puede sacar su lengua, su lengua está pegada
- Tiene un amiguito que le limpia los dientes: un pajarito que se mete en su boca y el cocodrilo no le hace nada
- Aunque parece malo, es bien buen papá y mamá, cuida mucho a sus bebés`
  },
  {
    id: "09",
    nombre: "LA TORTUGA",
    emoji: "🐢",
    archivo: "09-La-Tortuga.png",
    texto: `🐢 LA TORTUGA

*1. Tamaño y cuánto mide*
- Hay chiquitas y bien grandes
- La más chiquita mide solo *10 cm*, como tu manito
- La más grande, la tortuga laúd, mide hasta *2 metros* y pesa *900 kilos*, como un carro
- Las de tierra pesan de *1 a 200 kilos*
- Vive de *50 a 150 años*, ¡es el animal que más vive! Algunas viven más que las personas

*2. ¿De qué se alimenta?*
Depende de la tortuga:
- Las de tierra comen *pasto, hojas, flores y frutitas*, son herbívoras
- Las de mar comen *algas, medusas, camaroncitos y pescaditos*
- Les encanta la lechuga, el plátano y la zanahoria
- Comen despacito, muerden con su boquita dura, porque no tienen dientes

*3. ¿Dónde es su hábitat?*
- Vive en *casi todo el mundo*, en tierra y en mar
- Las de tierra viven en el campo, jardines y bosques
- Las de mar viven en el océano, y solo salen a la playa a poner sus huevitos
- En Perú, hay tortugas marinas en Tumbes, Piura y en la selva hay tortugas de río
- Le gusta el lugar con sol, agua y plantitas para comer

*4. ¿Cómo es su reproducción?*
- La mamá pone de *5 a 100 huevitos* en un hueco en la arena o tierra
- Los tapa y se va, no los cuida
- Los huevitos se quedan calientitos por *2 a 3 meses*
- Los bebés rompen el huevo solitos y salen corriendo al agua o a esconderse
- Si la arena es caliente, nacen hembritas, y si es fría, nacen machitos
- La tortuguita ya nace con su caparazón

*5. ¿Cómo es su evolución?*
- La tortuga es bien antigua, *vivía con los dinosaurios*, hace más de 200 millones de años
- Antes no tenía caparazón, tenía costillas anchas
- Poco a poco, sus costillas se fueron juntando y se hicieron duras, hasta convertirse en su caparazón
- Por eso ahora su caparazón es parte de su cuerpo, no se lo puede quitar, como si fuera su hueso

*6. Sus características*
- Tiene un *caparazón* duro que la protege, es como su casita que lleva a todos lados
- Cuando tiene miedo, esconde su cabeza, sus patitas y su colita adentro del caparazón
- Camina despacito, pero es bien fuerte y paciente
- No tiene dientes, tiene un pico duro para morder su comida
- Las de mar nadan bien bonito, con sus aletas como si volaran en el agua
- Puede aguantar *horas sin respirar* bajo el agua
- Es bien tranquila, no hace bulla, le gusta tomar sol

*7. Dato curioso*
- La tortuga *no se puede salir de su caparazón*, su caparazón es su columna y sus costillas
- Algunas tortugas lloran, pero no es porque estén tristes, es para botar la sal del mar por sus ojitos
- La tortuga marina puede viajar *10,000 km* en el mar, y siempre regresa a la misma playa donde nació, para poner sus huevitos
- Aunque camina lento, gana la carrera, como en el cuento de la liebre y la tortuga, porque nunca se rinde`
  },
  {
    id: "10",
    nombre: "EL PERRO",
    emoji: "🐶",
    archivo: "10-El-Perro.png",
    texto: `🐶 EL PERRO

*1. Tamaño y cuánto mide*
- Hay chiquitos y grandotes
- El más chiquito, el chihuahua, mide solo *15 cm*, como una botella
- El más grande, el gran danés, mide hasta *1 metro* parado, y parado en 2 patas mide más de 2 metros
- Pesa de *1 kilo a 90 kilos*, depende de la raza
- Vive de *10 a 15 años*, los chiquitos viven más que los grandes

*2. ¿De qué se alimenta?*
Es omnívoro, come de todo un poco:
- Come *croquetas, carne, pollo, arroz y verduras*
- Le encanta la zanahoria, la manzana y el plátano
- Toma bastante agüita
- *¡Ojo!* No puede comer chocolate, uvas, cebolla ni ajo, porque le hacen daño

*3. ¿Dónde es su hábitat?*
- Vive en *todo el mundo*, con las personas
- Vive en casas, en el campo, en granjas y en la calle, pero más feliz en una casa con su familia
- Le gusta el lugar con espacio para correr, con su camita y su platito de comida
- Es el primer animal que el hombre hizo su amigo, hace más de 15,000 años

*4. ¿Cómo es su reproducción?*
- La mamá está embarazada de *2 meses*, 60 días
- Tiene de *1 a 10 perritos* por vez, depende de la raza
- Los perritos nacen con los ojos cerrados y sin dientes
- A los 15 días abren sus ojitos
- Toman leche de su mamá por 1 mes y medio, hasta que ya pueden comer croquetas
- La mamá los cuida, los baña con su lengua y les enseña a jugar

*5. ¿Cómo es su evolución?*
- Antes, el perro era un *lobo*, que vivía en el bosque
- Los lobos más mansitos se acercaron a las personas para comer lo que sobraba
- Poco a poco, las personas los fueron cuidando y se hicieron sus amigos
- Con el tiempo, se hicieron más chiquitos, más mansos y con diferentes colores y formas, hasta convertirse en los perros que tenemos ahora
- Por eso el perro es primo del lobo

*6. Sus características*
- Tiene muy buen *olfato*, huele 10,000 veces mejor que nosotros, por eso puede encontrar cosas perdidas y hasta detectar enfermedades
- Escucha sonidos que nosotros no escuchamos
- Mueve su colita cuando está feliz
- Es bien *fiel*, nunca te abandona, te espera y te quiere aunque estés enojado
- Es bien inteligente, aprende a sentarse, a dar la patita, a traer la pelota y a cuidar la casa
- Tiene 4 patas, hocico, orejas y un pelaje de diferentes colores
- Le gusta que le rasquen la pancita y que lo saquen a pasear

*7. Dato curioso*
- El perro *suda por sus patitas* y por su lengua, por eso cuando tiene calor saca la lengua y jadea
- Cada perro tiene su nariz diferente, como nuestra huella, no hay 2 narices iguales
- El perro entiende hasta *250 palabras*, como un niño chiquito de 2 años
- Cuando bosteza y tú bostezas, es porque te quiere mucho, ¡se contagia de tu bostezo!
- Es el único animal que mira a los ojos a las personas para decirle que las quiere`
  },
  {
    id: "11",
    nombre: "EL GATO",
    emoji: "🐱",
    archivo: "11-El-Gato.png",
    texto: `🐱 EL GATO

*1. Tamaño y cuánto mide*
- Es chiquito y ágil
- Mide de *25 a 35 cm* de alto, como una regla larga
- Con su cola mide hasta *70 cm* de largo
- Pesa de *2 a 7 kilos*, los gatos gorditos pesan más
- Vive de *12 a 18 años*, algunos viven hasta 20 años, si los cuidan bien

*2. ¿De qué se alimenta?*
Es carnívoro, le gusta la carne:
- Come *croquetas, pollo, pescado y carne*
- Le encanta el atún y el pollito
- Toma agüita, pero poquita, porque no le gusta mucho el agua
- *¡Ojo!* No puede tomar leche de vaca de grande, le hace doler su pancita, mejor solo agüita y sus croquetas

*3. ¿Dónde es su hábitat?*
- Vive en *todo el mundo*, con las personas
- Vive en casas, en techos, en jardines y en el campo
- Le gusta el lugar calientito, con sol, con una camita suave y con un lugar alto para mirar todo
- Es el animal más popular para tener en casa, junto con el perro

*4. ¿Cómo es su reproducción?*
- La mamá está embarazada de *2 meses*, 60 días
- Tiene de *1 a 6 gatitos* por vez
- Los gatitos nacen con los ojos cerrados y bien chiquitos
- A los 10 días abren sus ojitos
- Toman leche de su mamá por 1 mes y medio
- La mamá los carga con su boca del cuellito, y les enseña a cazar y a limpiarse

*5. ¿Cómo es su evolución?*
- Antes, el gato era un *gato salvaje*, que vivía en el desierto y en el bosque
- Cuando las personas empezaron a guardar granos, vinieron los ratones a comérselos
- Los gatos vinieron a cazar a los ratones, y las personas los dejaron quedarse porque les ayudaban
- Poco a poco, se hicieron más mansitos y se quedaron a vivir en nuestras casas
- Por eso todavía le gusta cazar y salir de noche

*6. Sus características*
- Tiene *bigotes* largos, que le sirven para medir si pasa por un lugar chiquito
- Tiene uñas afiladas que puede esconder y sacar cuando quiere, como si fueran navajitas
- Tiene la lengua áspera, como una lija, para limpiarse y para peinarse
- Ve muy bien de noche, ve 6 veces mejor que nosotros en la oscuridad
- Cae siempre parado, aunque se caiga de alto, porque gira su cuerpo en el aire
- Es bien *limpio*, se baña solito lamiéndose todo el día
- Cuando está feliz, ronronea, hace un sonido como un motorcito: prrrrr

*7. Dato curioso*
- El gato *duerme 16 horas al día*, ¡duerme más que nosotros! Es el animal más dormilón
- Cuando te trae un ratón o un bichito, no es porque sea malo, es porque te está enseñando a cazar, como si fueras su bebé
- Los gatos no pueden saborear lo dulce, no sienten el sabor dulce como nosotros
- Cada gato tiene su maullido diferente, y solo maúlla para hablar con las personas, entre gatos no se maúllan, se hablan con otros sonidos
- Si te parpadea lento, te está diciendo "te quiero" en idioma gato`
  },
  {
    id: "12",
    nombre: "EL TIBURÓN",
    emoji: "🦈",
    archivo: "12-El-Tiburon.png",
    texto: `🦈 EL TIBURÓN

*1. Tamaño y cuánto mide*
- Hay chiquitos y gigantes
- El más chiquito, el tiburón linterna, mide solo *20 cm*, como tu manito
- El más grande, el tiburón ballena, mide hasta *12 metros*, como 2 buses juntos
- Pesa de *1 kilo a 20,000 kilos*, el tiburón ballena pesa como 3 elefantes
- Vive de *20 a 100 años*, depende del tiburón, el de Groenlandia puede vivir hasta 400 años

*2. ¿De qué se alimenta?*
Es carnívoro, come carne del mar:
- Come *peces, calamares, cangrejos, tortugas y focas*
- El tiburón ballena, que es el más grande, come *plankton*, que son bichitos chiquitos del mar, y camaroncitos
- No mastica mucho, muerde y traga
- Puede pasar *semanas sin comer*, después de comer bien

*3. ¿Dónde es su hábitat?*
- Vive en *todos los océanos del mundo*, en agua salada
- Vive en el mar profundo, en los arrecifes, y cerca de la costa
- En Perú, hay tiburones en el mar de Piura, Tumbes y en el Callao
- Le gusta el agua fría y caliente, depende del tiburón

*4. ¿Cómo es su reproducción?*
- Depende del tiburón:
- Unos ponen *huevos*, que parecen bolsitas raras, que se quedan en el fondo del mar
- Otros tienen a sus bebés *vivos*, adentro de su pancita
- La mamá tiburón tiene de *2 a 100 bebés* por vez
- Los bebés nacen ya solos, y desde chiquitos ya saben nadar y cazar
- La mamá no los cuida, los deja solitos desde que nacen

*5. ¿Cómo es su evolución?*
- El tiburón es bien, bien antiguo, *vivía antes que los dinosaurios*, hace más de 400 millones de años
- Antes era más chiquito y tenía escamas diferentes
- Con el tiempo se hizo más grande, con dientes filosos y un cuerpo perfecto para nadar rápido
- Casi no ha cambiado, porque su cuerpo ya era perfecto para ser el cazador del mar
- Por eso le dicen *fósil viviente*, igual que el cocodrilo

*6. Sus características*
- Tiene el cuerpo de *cartílago*, no de hueso como nosotros, por eso es más liviano y flexible
- Tiene *5 a 7 filas de dientes*, y cuando se le cae uno, le sale otro nuevo, ¡toda su vida! Puede tener hasta 3,000 dientes en su vida
- Tiene una nariz super buena, puede oler una gotita de sangre a *1 km* de distancia
- Tiene un sentido especial, puede sentir la electricidad de los animales, para encontrarlos aunque estén escondidos en la arena
- Nada bien rápido, hasta *70 km por hora*, el tiburón mako es el más rápido
- Tiene que estar nadando siempre, si se queda quieto se ahoga, porque así respira
- Tiene la piel áspera, como una lija

*7. Dato curioso*
- El tiburón *no es malo* como en las películas, casi nunca ataca a las personas, le tenemos más miedo nosotros que él a nosotros
- Las personas matan más tiburones que los tiburones a las personas
- El tiburón ballena es tan tranquilo, que los buzos nadan con él y no les hace nada
- No puede parpadear, por eso cuando va a morder, cierra sus ojos para protegerse
- Si le das la vuelta, se queda dormido, se llama inmovilidad tónica, ¡como si lo hipnotizarse!`
  },
  {
    id: "13",
    nombre: "EL CAMELLO",
    emoji: "🐪",
    archivo: "13-El-Camello.png",
    texto: `🐪 EL CAMELLO

*1. Tamaño y cuánto mide*
- Es bien alto y fuerte
- Mide de *1.80 a 2.30 metros* hasta su joroba, como una puerta
- Pesa de *400 a 800 kilos*, como un caballo gordote
- Vive de *40 a 50 años*
- Hay 2 tipos: el de 1 joroba, que se llama dromedario, y el de 2 jorobas, que se llama camello bactriano

*2. ¿De qué se alimenta?*
Es herbívoro, solo come plantas:
- Come *pasto seco, hojas, ramas, cactus y plantas del desierto* que otros animales no quieren comer
- Puede comer plantas con espinas, porque tiene la boca bien dura
- Come hasta *30 kilos al día*
- Toma *100 litros de agua* en 10 minutos, ¡como una tina llena de una sola vez!

*3. ¿Dónde es su hábitat?*
- Vive en el *desierto*, donde hace mucho calor de día y mucho frío de noche
- Vive en África, Asia y Medio Oriente, en el desierto del Sahara y en Arabia
- Le gusta el lugar con arena, sol y poquita agua
- Es el animal que mejor aguanta el desierto, por eso le dicen *"el barco del desierto"*

*4. ¿Cómo es su reproducción?*
- La mamá está embarazada de *13 meses*, más de un año
- Tiene solo *1 bebé* por vez, se llama camellito
- El camellito nace sin joroba, su jorobita sale después
- A las pocas horas de nacer, ya puede caminar
- Toma leche de su mamá por 1 año
- La mamá lo cuida mucho, y lo lleva con ella a todos lados

*5. ¿Cómo es su evolución?*
- Hace millones de años, el camello *vivía en América*, donde ahora es Estados Unidos
- Era chiquito, del tamaño de una cabra, y no tenía joroba
- Con el tiempo, viajó a otros lugares, y su cuerpo se hizo grande para aguantar el desierto
- Su joroba apareció para guardar comida, y sus patas se hicieron anchas para caminar en la arena sin hundirse

*6. Sus características*
- Tiene *joroba* en su espalda, pero *no guarda agua*, guarda grasa, que le sirve como comida cuando no hay nada que comer
- Tiene pestañas bien largas y 2 filas de pestañas, para que no le entre arena a los ojos
- Puede cerrar su nariz, como si fuera una puertita, para que no le entre arena cuando hay tormenta
- Tiene las patas anchas, como chanclas, para no hundirse en la arena
- Puede aguantar *15 días sin tomar agua*, y 1 mes sin comer
- No suda mucho, para no perder agua
- Es bien fuerte, puede cargar hasta *200 kilos* en su espalda, como si cargara a 3 personas

*7. Dato curioso*
- El camello puede tomar agua salada, ¡agua del mar! Y no le pasa nada
- Su leche es bien buena, la gente del desierto la toma todos los días
- Cuando está enojado, escupe, ¡puaaaj! Escupe comida de su pancita
- Puede ver bien lejos en el desierto, y se acuerda dónde hay agua, aunque haya pasado hace años
- Su cuerpo puede aguantar *50 grados de calor*, como si estuviera en un horno, y no le pasa nada`
  },
  {
    id: "14",
    nombre: "EL DELFÍN",
    emoji: "🐬",
    archivo: "14-El-Delfin.png",
    texto: `🐬 EL DELFÍN

*1. Tamaño y cuánto mide*
- Hay chiquitos y grandes
- El más chiquito, el delfín de Maui, mide solo *1.20 metros*, como un niño
- El más grande, la orca que también es un delfín, mide hasta *9 metros*, como un bus
- El delfín común mide de *2 a 3 metros*
- Pesa de *50 a 300 kilos*
- Vive de *25 a 50 años*

*2. ¿De qué se alimenta?*
Es carnívoro, come cosas del mar:
- Come *peces, calamares, camarones y cangrejos*
- Caza en grupo, se juntan para rodear a los peces, como si jugaran a atraparlos
- Come hasta *15 kilos de pescado al día*
- No mastica, traga el pescado entero, con la cabeza primero

*3. ¿Dónde es su hábitat?*
- Vive en *todos los océanos del mundo*, en agua salada y también en ríos
- Vive en el mar, cerca de la costa y en mar abierto
- En Perú, hay delfines en el mar de Piura, Tumbes y en la selva hay un delfín rosado, que vive en el río Amazonas
- Le gusta el agua calentita y donde hay muchos peces

*4. ¿Cómo es su reproducción?*
- La mamá está embarazada de *11 a 12 meses*, casi un año
- Tiene solo *1 bebé* por vez, se llama delfincito
- El bebé nace en el agua, y la mamá lo empuja rapidito a la superficie para que respire
- Toma leche de su mamá por 1 año y medio
- La mamá lo cuida por 3 años, le enseña a cazar y a jugar
- El papá no se queda, la mamá es la que cuida al bebé

*5. ¿Cómo es su evolución?*
- Hace millones de años, el delfín *vivía en la tierra*, era como un animal con 4 patas, parecido a un lobito
- Poco a poco, se fue metiendo al agua para buscar comida
- Sus patas de adelante se convirtieron en *aletas*, y sus patas de atrás desaparecieron
- Su nariz se fue subiendo hasta arriba de su cabeza, y se convirtió en un huequito para respirar, que se llama espiráculo
- Por eso ahora es un mamífero, no un pez, aunque vive en el agua

*6. Sus características*
- Es un *mamífero*, no un pez, respira aire como nosotros, por eso tiene que salir a la superficie a respirar
- Tiene un huequito arriba de su cabeza para respirar, cuando sale, bota agua por ahí, ¡como una fuente!
- Es bien *inteligente*, es el animal más inteligente del mar, aprende trucos, se reconoce en el espejo y se llama por su nombre con un silbido
- Se comunica con *silbidos y chasquidos*, cada delfín tiene su propio silbido, como su nombre
- Duerme con *un ojo abierto y la mitad de su cerebro despierto*, para no ahogarse y para seguir nadando
- Nada hasta *40 km por hora*, y puede saltar hasta *6 metros* fuera del agua, ¡como si volara!
- Es bien juguetón, le gusta jugar con pelotas, saltar con las olas y seguir a los barcos

*7. Dato curioso*
- El delfín *sonríe siempre*, pero no es porque esté feliz, es porque su boca tiene esa forma, ¡siempre parece que está sonriendo!
- Cuando duerme, no se ahoga, porque su cerebro le dice que tiene que salir a respirar
- Los delfines se ayudan entre ellos, si uno está enfermo, los demás lo empujan para que respire
- El delfín rosado del Amazonas se pone rosado cuando está emocionado o cuando juega
- Le encanta que le rasquen la pancita, y si le hablas, te escucha y te responde con silbidos`
  },
  {
    id: "15",
    nombre: "EL ÁGUILA",
    emoji: "🦅",
    archivo: "15-El-Aguila.png",
    texto: `🦅 EL ÁGUILA

*1. Tamaño y cuánto mide*
- Es una de las aves más grandes
- Mide de *70 cm a 1 metro*, como un niño chiquito
- Con sus alas abiertas mide hasta *2.30 metros*, como 2 brazos grandes juntos
- Pesa de *3 a 7 kilos*, las hembras son más grandes que los machos
- Vive de *20 a 30 años*, en la naturaleza, y en cautiverio hasta 50 años

*2. ¿De qué se alimenta?*
Es carnívora, come carne:
- Come *peces, conejos, ratones, serpientes, patos y otros pajaritos*
- El águila calva come más pescado, por eso vive cerca de ríos y lagos
- Caza desde el cielo, ve a su presa desde bien lejos y baja volando super rápido
- Come hasta *1 kilo al día*, y a veces guarda comida para después

*3. ¿Dónde es su hábitat?*
- Vive en *todo el mundo*, menos en la Antártida
- Vive en montañas, bosques, desiertos y cerca del mar y ríos
- En Perú, hay águila arpía en la selva, que es la más fuerte del mundo, y águila mora en los Andes
- Le gusta el lugar alto, con árboles grandes y rocas, para hacer su nido y ver todo desde arriba

*4. ¿Cómo es su reproducción?*
- La mamá pone *1 o 2 huevitos*
- Papá y mamá se turnan para cuidar el huevo, lo calientan por *35 a 45 días*
- El bebé nace con plumitas blancas y con los ojos cerrados
- Papá y mamá le traen comida en su pico, pedacitos de carne
- A los 3 meses, el bebé ya puede volar
- El águila busca a su pareja para toda la vida, siempre vuelve al mismo nido cada año

*5. ¿Cómo es su evolución?*
- Hace millones de años, el águila era un pájaro más chiquito
- Con el tiempo, sus alas se hicieron más grandes y fuertes, para volar bien alto y lejos
- Sus garras se hicieron más filosas y fuertes, para agarrar a su presa
- Su pico se hizo curvo y fuerte, para romper la carne
- Por eso ahora es la mejor cazadora del cielo

*6. Sus características*
- Tiene la *vista más buena* de todos los animales, ve 8 veces mejor que nosotros, puede ver un conejo a *3 km* de distancia
- Tiene garras bien fuertes, que se llaman garras, con las que agarra a su presa y no la suelta
- Tiene un pico curvo y filoso, como un gancho
- Puede volar hasta *160 km por hora* cuando baja a cazar, ¡más rápido que un carro!
- Puede volar bien alto, hasta *3,000 metros*, donde casi no hay aire
- Su nido es bien grande, mide hasta *2 metros*, y lo hace con ramas, y lo usa por muchos años
- Es bien valiente, no le tiene miedo a nada

*7. Dato curioso*
- El águila es el *símbolo de Estados Unidos* y de muchos países, porque significa fuerza y libertad
- Cuando el águila se hace viejita, su pico y sus garras se ponen viejas, y ella misma se los quita contra una roca, y le salen nuevos, ¡como si volviera a nacer! Por eso la gente dice que el águila se renueva
- El águila no le tiene miedo a la tormenta, cuando hay tormenta, vuela por encima de las nubes, para estar tranquila
- La mamá águila enseña a volar a su bebé empujándolo del nido, ¡pero siempre lo está cuidando abajo!
- Puede ver de día y de noche, pero de día ve mejor`
  }
];

function renderizarTarjetas() {
  const grid = document.getElementById("gridAnimales");
  grid.innerHTML = "";

  animales.forEach((animal) => {
    const card = document.createElement("div");
    card.className = "card";
    card.dataset.nombre = animal.nombre.toLowerCase();

    card.innerHTML = `
      <span class="badge">Animal #${animal.id}</span>
      <h2>${animal.emoji} ${animal.nombre}</h2>
      <div class="qr-wrapper" id="qr-box-${animal.id}"></div>
      <div class="char-count">${animal.texto.length} caracteres • Lectura sin internet</div>
      <button class="btn btn-download" onclick="descargarQR('${animal.id}', '${animal.archivo}')">⬇️ Descargar QR (PNG)</button>
      <button class="btn btn-text" onclick="toggleTexto('${animal.id}')">📄 Ver texto del QR</button>
      <div class="preview-text" id="texto-${animal.id}">${animal.texto}</div>
    `;

    grid.appendChild(card);

    new QRCode(document.getElementById(`qr-box-${animal.id}`), {
      text: animal.texto,
      width: 900,
      height: 900,
      colorDark: "#000000",
      colorLight: "#ffffff",
      correctLevel: QRCode.CorrectLevel.L
    });
  });
}

function crearCanvasConMargen(id) {
  const contenedor = document.getElementById(`qr-box-${id}`);
  const canvasOriginal = contenedor.querySelector("canvas");
  const imgOriginal = contenedor.querySelector("img");

  const margen = 60;
  const tamanoQR = 900;
  const tamanoTotal = tamanoQR + margen * 2;

  const canvasFinal = document.createElement("canvas");
  canvasFinal.width = tamanoTotal;
  canvasFinal.height = tamanoTotal;

  const ctx = canvasFinal.getContext("2d");
  ctx.fillStyle = "#ffffff";
  ctx.fillRect(0, 0, tamanoTotal, tamanoTotal);

  if (canvasOriginal) {
    ctx.drawImage(canvasOriginal, margen, margen, tamanoQR, tamanoQR);
  } else if (imgOriginal) {
    ctx.drawImage(imgOriginal, margen, margen, tamanoQR, tamanoQR);
  }
  return canvasFinal;
}

function descargarQR(id, nombreArchivo) {
  const canvasFinal = crearCanvasConMargen(id);
  const enlace = document.createElement("a");
  enlace.download = nombreArchivo;
  enlace.href = canvasFinal.toDataURL("image/png");
  document.body.appendChild(enlace);
  enlace.click();
  document.body.removeChild(enlace);
}

async function descargarTodosZIP() {
  const btn = document.getElementById("btnZip");
  const textoOriginal = btn.textContent;
  btn.textContent = "⏳ Preparando archivo ZIP...";
  btn.disabled = true;

  try {
    const zip = new JSZip();
    const carpeta = zip.folder("15-QR-Animales");

    for (const animal of animales) {
      const canvasFinal = crearCanvasConMargen(animal.id);
      const dataUrl = canvasFinal.toDataURL("image/png");
      const base64Data = dataUrl.split(",")[1];
      carpeta.file(animal.archivo, base64Data, { base64: true });
    }

    const blob = await zip.generateAsync({ type: "blob" });
    const enlace = document.createElement("a");
    enlace.href = URL.createObjectURL(blob);
    enlace.download = "15-QR-Animales.zip";
    document.body.appendChild(enlace);
    enlace.click();
    document.body.removeChild(enlace);
    URL.revokeObjectURL(enlace.href);
  } finally {
    btn.textContent = textoOriginal;
    btn.disabled = false;
  }
}

function toggleTexto(id) {
  const el = document.getElementById(`texto-${id}`);
  el.classList.toggle("open");
}

function filtrarAnimales() {
  const filtro = document.getElementById("buscador").value.toLowerCase().trim();
  document.querySelectorAll(".card").forEach((card) => {
    const coincide = card.dataset.nombre.includes(filtro);
    card.style.display = coincide ? "flex" : "none";
  });
}

window.addEventListener("DOMContentLoaded", renderizarTarjetas);
</script>
</body>
</html>
