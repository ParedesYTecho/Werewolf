<p align="center">
  <img src="assets/brand/banner.png" alt="Werewolf, Pueblo Duerme: bosque y montañas de noche, luna llena sobre una villa gótica" width="100%">
</p>

<p align="center"><i>El pueblo duerme. La sospecha despierta.</i></p>

<p align="center">
  <a href="https://discord.com/oauth2/authorize?client_id=1386739677729652888&scope=bot+applications.commands&permissions=2269667146296384"><b>Añadir a Discord</b></a>
  &nbsp;·&nbsp;
  <a href="https://werewolfdashboard.vercel.app">Web</a>
  &nbsp;·&nbsp;
  <a href="https://werewolfdashboard.vercel.app/roles">Roles</a>
  &nbsp;·&nbsp;
  <a href="https://werewolfdashboard.vercel.app/dashboard">Dashboard</a>
  &nbsp;·&nbsp;
  <a href="docs/caso-tecnico.md">Caso técnico</a>
  &nbsp;·&nbsp;
  <a href="README.en.md">English</a>
</p>

Werewolf es un bot de Discord para jugar a Hombres Lobo sin que nadie haga de narrador. Reparte los roles por mensaje privado, dirige la noche y el día en un canal de tu servidor, cuenta los votos y guarda el resultado. Se juega en español o en inglés.

<p align="center">
  <a href="https://werewolfdashboard.vercel.app/partida/ejemplo"><picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/partida/repeticion-dia-es.gif">
    <img src="assets/partida/repeticion-noche-es.gif" alt="Repetición animada de una partida ficticia de ocho jugadores: dos noches, dos votaciones y victoria de la aldea" width="100%">
  </picture></a>
  <br><sub>Repetición de una partida ficticia de ocho jugadores. <a href="https://werewolfdashboard.vercel.app/partida/ejemplo">Ábrela en la web</a> y avanza a tu ritmo.</sub>
</p>

## Empezar

1. [Añade el bot](https://discord.com/oauth2/authorize?client_id=1386739677729652888&scope=bot+applications.commands&permissions=2269667146296384) a tu servidor.
2. Elige con `/channel` el canal donde se va a jugar.
3. Abre una sala con `/start`. Los demás entran con el botón o con `/join`.

`/help` enseña todos los comandos. La mayoría funciona también mencionando al bot o con el prefijo `ww!`, que cada servidor puede cambiar.

<details>
<summary>¿Qué permisos pide el bot?</summary>

No pide permiso de Administrador.

- **Ver canales, enviar mensajes, insertar enlaces y leer el historial.** Para llevar la partida y las votaciones.
- **Gestionar roles.** Para el rol «Jugando», los roles por racha, silenciar a los eliminados y cerrar el canal en las fases que lo piden.
- **Gestionar mensajes, fijar mensajes y añadir reacciones.** Para fijar la sala y las votaciones y responder con una reacción a algunos comandos.
- **Mencionar @everyone, @here y todos los roles.** Para que `/mention` pueda avisar al rol configurado aunque no sea mencionable.
- **Enviar mensajes en hilos.** Por si se juega en un hilo.
- **Crear eventos.** Para programar partidas con `/schedule`. Si ya tenías el bot, comprueba este permiso antes de programar la primera.

El prefijo `ww!` necesita la intent privilegiada de contenido de mensajes (*Message Content*). El bot solo lee el texto para reconocer comandos y no lo guarda.

Si el canal de juego tiene permisos propios, por ejemplo porque es privado, dale acceso al rol del bot.
</details>

<details>
<summary>¿Qué datos guarda?</summary>

Identificadores de Discord (usuario, servidor, canales y roles), el nombre público que sale en los rankings, las estadísticas de juego y la configuración de cada servidor. No guarda los mensajes del chat. Si un administrador activa la economía de UnbelievaBoat, su token se guarda cifrado.

El detalle está en la [política de privacidad](https://werewolfdashboard.vercel.app/privacy) y los [términos](https://werewolfdashboard.vercel.app/terms). Para pedir que borren tus datos o resolver una duda, usa el contacto de la [web](https://werewolfdashboard.vercel.app).
</details>

<details>
<summary>¿Se puede dejar una partida programada?</summary>

Sí. Quien tenga el permiso **Gestionar eventos** puede preparar la cita en el dashboard y crear el evento de Discord con `/schedule`. Unos diez minutos antes, el bot avisa en el canal, que tiene que ser público, y puede mencionar a un máximo de 40 personas que marcaron «Me interesa».

Marcar «Me interesa» no reserva plaza: hay que entrar en la sala con el botón o con `/join`. El anfitrión entra solo si figura entre los interesados.
</details>

## Cómo es una partida

Cada jugador recibe su rol por mensaje privado. Después, la noche y el día se alternan hasta que gana un bando.

<table>
  <tr>
    <td width="50%" align="center" valign="top"><img src="assets/partida/noche.png" alt="Un lobo aúlla sobre una roca ante la luna llena" width="100%"><br><b>Noche</b><br>Los roles con poder actúan por privado: investigan, protegen o atacan.</td>
    <td width="50%" align="center" valign="top"><img src="assets/partida/dia.png" alt="Amanece detrás de la iglesia del pueblo" width="100%"><br><b>Día</b><br>El pueblo descubre quién ha muerto y debate en el canal.</td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><img src="assets/partida/votacion.png" alt="Cinco vecinos se señalan unos a otros en lo alto de una colina" width="100%"><br><b>Votación</b><br>Todos votan a quién eliminar. Cuando cae, se sabe qué rol tenía.</td>
    <td width="50%" align="center" valign="top"><img src="assets/partida/final.png" alt="Tres aldeanos celebran la victoria con antorchas" width="100%"><br><b>Final</b><br>Gana el primer bando que cumple su objetivo.</td>
  </tr>
</table>

Si olvidas tu rol o pierdes el menú de la noche, `/myrole` te dice quién eres, en qué fase está la partida y qué te toca hacer. Solo lo ves tú.

## Modos

| Modo | Jugadores | Qué cambia |
|---|---|---|
| **Ranked** | 5 a 20 | Cuenta para el ranking del servidor. El voto es siempre anónimo y puede haber premios por racha. |
| **Casual** | 5 a 20 | Las mismas reglas y el mismo reparto, sin nada en juego. El voto anónimo es opcional. |
| **One&nbsp;Night** | 3 a 10 | Una noche, un debate y un voto secreto, con roles propios. Al final el bot cuenta quién robó, quién cambió cartas y quién votó a quién. |

## Los 28 roles

<p align="center">
  <a href="https://werewolfdashboard.vercel.app/roles"><img src="assets/roles/retratos.png" alt="Retratos en pixel art de los 28 roles: la manada, los que van por su cuenta y la aldea" width="100%"></a>
</p>

Son 22 de la aldea, 4 de la manada y 2 que van por su cuenta. El bot arma el mazo según cuántos seáis, así que no salen todos en cada partida.

La [enciclopedia](https://werewolfdashboard.vercel.app/roles) explica los 28 roles clásicos y los 11 de One Night, cada uno con un consejo. En [Meta y balance](https://werewolfdashboard.vercel.app/meta) se ve con qué frecuencia sale cada rol según el tamaño de la mesa.

## Dashboard

Al [dashboard](https://werewolfdashboard.vercel.app/dashboard) se entra con la cuenta de Discord. Ahí tienes, servidor por servidor, tus estadísticas, tus logros, la clasificación y el historial. Las partidas terminadas se pueden volver a ver paso a paso; la repetición enseña solo lo que fue público y solo la ven los miembros del servidor.

Quien administra el servidor cambia ahí los ajustes, sin comandos:

- el canal de las partidas y el rol al que avisa `/mention`;
- un rol «Jugando» durante la partida y roles por racha de victorias;
- silenciar a los eliminados y cerrar el canal mientras se vota o durante la noche;
- monedas de UnbelievaBoat como recompensa.

Para que el bot pueda dar un rol, el suyo tiene que estar por encima en la lista del servidor.

## Por dentro

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/arquitectura-light-es.svg">
    <img src="assets/diagrams/arquitectura-dark-es.svg" alt="El bot, en Python, juega las partidas en Discord y guarda los datos en PostgreSQL. La web y el dashboard, en Next.js, usan esa misma base de datos y el inicio de sesión de Discord." width="600">
  </picture>
</p>

- El bot está escrito en Python con discord.py. La web y el dashboard, en Next.js 16 y React 19.
- La partida se guarda mientras se juega. Si el bot se reinicia, sigue desde el último punto guardado.
- Si al bot le falta un permiso en Discord, la partida continúa y el fallo queda registrado.
- Cada cambio pasa pruebas automáticas y una simulación de partidas antes de publicarse.

El [caso técnico](docs/caso-tecnico.md) cuenta cinco problemas reales del proyecto, cómo se resolvieron y qué límites quedan.

El código fuente es privado; este repositorio presenta el proyecto. Las novedades de cada versión están en el [historial de cambios](https://werewolfdashboard.vercel.app/cambios), y el [estado del servicio](https://werewolfdashboard.vercel.app/estado) dice si el bot, la base de datos y la web responden.

<p align="center">
  <img src="assets/brand/app-icon.png" width="56" alt="Icono de Werewolf: lobo aullando ante la luna llena"><br>
  <sub>© 2026 Werewolf. Todos los derechos reservados.<br>
  Proyecto independiente, no afiliado a Discord ni a UnbelievaBoat. Discord es una marca de Discord Inc.</sub>
</p>
