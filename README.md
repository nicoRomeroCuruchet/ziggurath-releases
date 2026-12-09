# Ziggurath

**Un juego de rol multijugador en línea, en una Mesopotamia imaginada.**

![El héroe en la pantalla de inicio, frente a la ciudad y su zigurat](media/baile.gif)

Ziggurath es un MMORPG para PC: un mundo compartido en tiempo real, con una ciudad en ruinas en medio
del desierto, un zigurat en su centro y una mazmorra bajo la arena. Lo hacemos en Buenos Aires, entre dos
personas.

Y una regla que no se negocia: **nunca pay to win**. Nada que dé ventaja en el juego se vende por dinero;
todo se gana jugando.

![La ciudad en ruinas y su zigurat, vista desde arriba](media/ciudad-zigurat.jpg)

![La misma ciudad de noche, con las antorchas encendidas](media/ciudad-zigurat-noche.jpg)

## Descargar

Última versión: **[descargar Ziggurath](https://github.com/nicoRomeroCuruchet/ziggurath-releases/releases/latest)**

| Sistema | Archivo |
| --- | --- |
| Windows (64 bits) | `Ziggurath-Setup.exe` (instalador, ~1 GB) |
| Linux (64 bits) | `Ziggurath-linux.tar.gz` (~1 GB) |

Los otros archivos de la página (`latest.json`, `latest.json.sig` y el código fuente que GitHub agrega
solo) no hacen falta: los usa el juego para actualizarse.

## Instalar en Windows

1. Descargá `Ziggurath-Setup.exe` y abrilo.
2. Windows puede mostrar el aviso **"Windows protegió su PC"**. Aparece porque el instalador todavía no
   tiene firma digital de Microsoft, algo habitual en juegos independientes. Para seguir, hacé clic en
   **"Más información"** y después en **"Ejecutar de todas formas"**.
3. El instalador no pide permisos de administrador. Al terminar, Ziggurath queda en el menú Inicio (y en
   el escritorio, si elegís el acceso directo).

## Instalar en Linux

1. Descargá `Ziggurath-linux.tar.gz` y descomprimilo donde quieras:
   ```bash
   tar -xzf Ziggurath-linux.tar.gz
   ```
2. Se crea la carpeta `Ziggurath/`. Para jugar:
   ```bash
   ./Ziggurath/Ziggurath.x86_64
   ```

## Cómo entrar

> **Servidor:** `201.32.135.234`. Es la dirección que el juego ofrece al abrirse. Si en la pantalla de
> inicio ves otra (por ejemplo, la del servidor de prueba anterior), borrala y escribí esa.

1. En la pantalla de inicio, elegí **"Create account"** y creá una cuenta con un nombre de usuario y una
   contraseña.
2. Creá tu personaje (**"New character"**) y entrá con **"Enter the world"**.
3. El juego se actualiza solo: cuando sale una versión nueva, la descarga, la instala y vuelve a abrirse.

Por ahora el juego está en inglés.

## Cómo se juega

Todo se maneja con el mouse: un clic indica adónde caminar o a quién atacar, y las teclas del 1 al 5
lanzan las habilidades. Explorá el desierto y la ciudad en ruinas, bajá a la mazmorra, enfrentá a sus
criaturas y ayudá a otros jugadores con habilidades de apoyo.

![Combate contra un escorpión de piedra en el oasis](media/combate.jpg)

![El oasis entre las dunas](media/oasis.jpg)

## Estado

Ziggurath es un **prototipo en desarrollo** (versión 0.2.23). Hoy hay una clase jugable, el Místico,
el desierto con la ciudad en ruinas y una mazmorra. Puede haber errores, y el servidor puede no estar
disponible en algunos momentos.
