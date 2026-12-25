<img src="docs/icon.jpg" alt="Ícono de oUnZe Hexen II" width="128" align="right">

# oUnZe Hexen II

**Hexen II y Portal of Praevus en la Nintendo Switch 2**, con [Hammer of Thyrion (uHexen2)](https://sourceforge.net/projects/uhexen2/).

[English](README.md) · [Descargas](https://github.com/nealcobu-1989/oUnZe-Hexen2/releases) · [Archivos del juego](docs/GAME-FILES.es.md) · [Los otros ports](#los-otros-ports)

> No oficial y sin datos del juego: necesitas tu propia copia. Los problemas de este port se reportan aquí.

## Instalación

1. Descomprime el release en la raíz de la SD.
2. Copia la carpeta `data1` de tu Hexen II (los `pak`, `progs.dat`, `progs2.dat`, `hexen.rc` y `strings.txt`) a `sdmc:/switch/hexen2/`.
3. Ábrelo desde el menú homebrew.

[Archivos del juego](docs/GAME-FILES.es.md) dice qué copiar, con tamaños, y qué ediciones sirven.

## Qué hace

- Hexen II 1.11, la expansión y mods, con la música del CD en archivos OGG.
- Actualiza en la consola una copia original en CD (1.03) a la 1.11.
- Cuatro tamaños de imagen, benchmark, giroscopio y launcher en once idiomas.
- Red por UDP: es nueva y ha tenido pocas pruebas.

## Cómo se construyó

Usa el renderizador por software original: la CPU dibuja cada píxel y la pantalla escala la imagen. La capa de consola partió de
HeXen2NX, de hazevauks, y creció con el launcher, el benchmark, los tamaños de imagen y el giroscopio.

El detalle técnico está en [el README en inglés](README.md#how-it-was-built).

## Agradecimientos

A **Ozkan Sezer, Steven Atkinson** y todos los que hacen Hammer of Thyrion y Anvil of Thyrion, que han mantenido vivo este juego; a
**hazevauks** por HeXen2NX; a **Joshua MacDonald** por xdelta3; y a **Raven Software** e **id Software**. Detalles en
[CREDITS.md](CREDITS.md).

## Hecho con Claude

Este port se desarrolló con **Claude**, el modelo de IA de Anthropic. Claude escribió la mayor parte del código, los parches,
los scripts y la documentación. El mantenedor del proyecto dirigió el trabajo, decidió qué debía ser el port y lo probó en una
Switch 2 real.

## Los otros ports

- [oUnZeDoom](https://github.com/nealcobu-1989/oUnZeDoom): Doom, Heretic, Hexen, Strife y mods
- [oUnZe-Raze](https://github.com/nealcobu-1989/oUnZe-Raze): Blood, Duke Nukem 3D, Shadow Warrior y más
- [oUnZe-Quake](https://github.com/nealcobu-1989/oUnZe-Quake): Quake
- [oUnZe-Quake2](https://github.com/nealcobu-1989/oUnZe-Quake2): Quake II
- [oUnZe-RTCW](https://github.com/nealcobu-1989/oUnZe-RTCW): Return to Castle Wolfenstein
- [libounze](https://github.com/nealcobu-1989/libounze): la librería que comparten, para quien quiera traer otro motor
