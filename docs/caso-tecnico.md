# Caso técnico: Werewolf

[Volver al README](../README.md) · [English](technical-case.md)

Werewolf es un bot de Discord para jugar a Hombres Lobo sin narrador, con un dashboard web y una base de datos compartida. El código es privado. Este texto cuenta cinco problemas reales del proyecto, cómo se abordaron y qué límites quedan. No publica cifras de uso.

## Arquitectura en pocas líneas

- **Bot:** Python y discord.py. Cada partida vive en el canal donde se abre. El estado (jugadores, fase, votos) está separado de los comandos que lo manejan y del motor que lo avanza.
- **Roles como estrategias:** cada rol es una clase con su lógica nocturna, en lugar de una cadena de condicionales. Añadir o cambiar un rol no obliga a tocar el bucle de la partida.
- **Datos:** Supabase (PostgreSQL). El bot y el dashboard leen y escriben el mismo esquema.
- **Dashboard:** Next.js 16 con React 19 e inicio de sesión de Discord.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/arquitectura-light-es.svg">
    <img src="../assets/diagrams/arquitectura-dark-es.svg" alt="Arquitectura: Discord y el bot (Render) se comunican; el bot y el dashboard (Vercel) comparten la base de datos de Supabase; el dashboard usa el inicio de sesión de Discord." width="100%">
  </picture>
</p>

## 1. Mazos calculados en lugar de configuraciones fijas

Un reparto de roles fijo funciona para una mesa de ocho y se rompe en una de veinte. El bot genera el mazo a partir del número de jugadores y de lo que aporta cada rol, aplica reglas que descartan combinaciones injugables y reserva tres cartas centrales para los roles que las usan. El límite es de 20 jugadores (23 cartas con las centrales).

Para no depender de la intuición, una simulación Monte Carlo juega partidas con agentes heurísticos y mide cómo gana cada bando según el tamaño de la mesa. Forma parte de las comprobaciones de cada pull request. Mide tendencias del reparto, no la calidad de una partida con personas.

## 2. Aislamiento por servidor

Las estadísticas, los logros y la configuración se guardan por servidor: la clave de cada tabla de estadísticas incluye el identificador del servidor. Aun así, una revisión del proyecto encontró un fallo de aislamiento: cambiar el ajuste de anonimato en un servidor podía modificar partidas en curso de otros servidores.

El fallo se reprodujo primero con un test que fallaba y solo después se corrigió. El ajuste actúa ahora únicamente sobre el servidor que lo edita y no desanonimiza una partida Ranked ya empezada. El test se quedó como regresión.

## 3. Un bot que se silencia a sí mismo

El bot se invita sin permiso de Administrador. Eso tiene un efecto secundario: para cerrar el canal mientras se vota se quita a todos el permiso de enviar mensajes, y el bot también deja de poder hablar.

La solución es concederle ese permiso en el canal antes de cerrarlo. Si Discord lo rechaza, el cierre no se aplica: se prefiere una partida con el canal abierto a una partida sin voz. La invitación y el dashboard comparten una única definición de permisos para que no se desalineen.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="../assets/diagrams/canal-light-es.svg">
    <img src="../assets/diagrams/canal-dark-es.svg" alt="Cierre del canal: el bot se concede permiso para escribir antes de cerrarlo; si Discord lo rechaza, el canal queda abierto." width="100%">
  </picture>
</p>

## 4. Identificadores de Discord y JavaScript

Los identificadores de Discord superan el mayor entero que JavaScript representa con exactitud (2^53). Leerlos con un análisis JSON normal los redondea y apunta a otro servidor o usuario. El dashboard trata esos valores como cadenas de principio a fin, con lecturas y escrituras que conservan el valor exacto.

## 5. Una memoria que solo crecía

En los gráficos del hosting, el bot pasó de 226 a 478 MB en tres días. El límite del plan son 512: al llegar ahí, el proceso se reinicia y corta la partida que haya en marcha.

Los primeros sospechosos eran los mensajes de Discord y la caché de miembros. Un banco de pruebas con 46 000 miembros simulados y 100 000 mensajes los descartó: la memoria no se movía. El mismo banco, con las consultas que el bot hace a la base de datos cada pocos segundos, sí la hacía crecer, pero solo con la versión exacta de Python del hosting (3.14.3):

| 4000 consultas | Python 3.14.3 | Python 3.14.6 |
|---|---|---|
| Memoria al empezar | 118 MB | 118 MB |
| Memoria al acabar | 145 MB y subiendo | 121 MB, estable |

Python 3.14 estrenó un recolector de basura incremental que sus autores retiraron en la 3.14.5 por este motivo. Cada consulta deja objetos que se apuntan entre sí, y ese recolector no llegaba a liberarlos. El hosting elegía la versión por su cuenta; ahora la fija un archivo del repositorio, que también usan las comprobaciones automáticas.

## Pruebas e integración continua

Cada cambio entra mediante una pull request. Un flujo de GitHub Actions comprueba la sintaxis, importa el bot (lo que registra todos los comandos), ejecuta la batería de tests y lanza una simulación Monte Carlo. Superarlo es requisito para fusionar. Los defectos confirmados llevan su test de regresión. Así quedó corregido, por ejemplo, que el guardado de partidas sumara puntos y logros a Casual y One Night, que no puntúan, y que el bot pisara con una copia antigua un ajuste recién guardado desde el dashboard: ahora cada escritura comprueba una revisión de la configuración y reintenta si alguien escribió antes.

Las reglas del reglamento están escritas como pruebas. Para saber si esas pruebas sirven, una herramienta cambia cada regla a propósito y comprueba que alguna prueba falla. Otra batería genera noches al azar y verifica que el resultado cumple siempre las mismas condiciones. El día y la votación del modo clásico se prueban de extremo a extremo con el menú de voto real, y hay pruebas con dos partidas a la vez para comprobar que no se mezclan. Las consultas y restricciones de la base de datos se prueban contra un PostgreSQL que corre en memoria.

Lo que este conjunto no demuestra: un test en verde no significa que el juego esté completamente probado. No hay pruebas contra Discord real, las simulaciones usan agentes heurísticos y la cobertura no se mide.

## Límites conocidos

Si el bot se reinicia en mitad de una partida, la retoma desde el último punto guardado, también en One Night, y hay pruebas que lo comprueban etapa por etapa. Hay cosas que no vuelven: un lobby sin empezar se pierde, y si el reinicio cae en pleno día, el debate y la votación empiezan de nuevo.
