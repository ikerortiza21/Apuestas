# Apuestas por días

Web de apuestas de fútbol organizada **por días** y, dentro de cada día, **por campeonato** (Champions League, LaLiga…).
Cada página de campeonato trae cuotas de bet365 publicadas por comparadores, una apuesta prudente y una soñadora por partido, y los datos de equipos y jugadores que las explican.

Web publicada: https://ikerortiza21.github.io/Apuestas/

## Estructura

```
index.html                     Portada: lista de días y filtro por campeonato
2026-12-09/index.html          Día: partidos del día agrupados por campeonato
2026-12-09/champions/index.html  Champions League del 9 dic 2026
```

## Añadir un día o un campeonato

1. Crea la carpeta `AAAA-MM-DD/<campeonato>/` con su `index.html` (campeonatos: `champions`, `laliga`, `europa`, `copa`, `premier`).
2. Crea o actualiza `AAAA-MM-DD/index.html` con los partidos del día.
3. Añade el día en la lista `DIAS` de `index.html` (y el campeonato en `COMPS` si es nuevo).

Solo mayores de 18. No es un consejo de apuesta. Juego responsable: https://www.jugarbien.es
