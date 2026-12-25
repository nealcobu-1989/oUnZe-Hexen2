# Archivos del juego: qué copiar y qué versiones sirven

[English](GAME-FILES.md) · [Volver a oUnZe Hexen II](../README.es.md)

El port no incluye datos del juego: los copias de tu propia copia (Steam, GOG o los discos originales). Primero descomprime el
port en la raíz de la SD y después agrega los archivos de abajo. Los programas de Windows (`.exe`, `.dll`) nunca se usan.

"Verificado" quiere decir que la consola del mantenedor se armó con esos mismos archivos. "Debería servir" quiere decir que
el motor los soporta, pero nadie los ha probado en este port: si lo haces, cuéntanos cómo te fue.

Todo va en `sdmc:/switch/hexen2/`. El motor necesita la **versión 1.11** del juego.

| Copia | A | Tamaño del archivo verificado |
| --- | --- | --- |
| `data1/pak0.pak` | `sdmc:/switch/hexen2/data1/` | 22.704.056 bytes |
| `data1/pak1.pak` | la misma carpeta | 75.601.170 bytes |
| `data1/progs.dat`, `progs2.dat`, `hexen.rc`, `strings.txt` | la misma carpeta | **No los olvides:** sin `progs.dat` el juego no arranca |
| `music/` (GOG) | `sdmc:/switch/hexen2/data1/music/` | Opcional |

- **GOG y Steam** venden la versión 1.11. La de GOG trae además la música del CD.
- **Un CD original** tiene la versión 1.03 (`pak0.pak` de 21.714.275 bytes). Cópialo igual: el launcher ofrece actualizarlo en la
  consola con X. Ese camino ha tenido menos pruebas.
- **Portal of Praevus**, la expansión, hoy no se vende. Sale de su CD: copia la carpeta `portals` con `pak3.pak`, `progs.dat`,
  `hexen.rc`, `strings.txt`, `puzzles.txt`, `infolist.txt` y `default.cfg`. Verificado.
