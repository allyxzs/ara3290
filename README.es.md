# Tapicería · Planificador de proyecto · ARA 3290

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planifica cuánto espuma y tela necesita un proyecto de tapicería, con margen de desperdicio y costo.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planifica cuánto espuma y tela necesita un proyecto de tapicería, con margen de desperdicio y costo. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Mide dos veces, corta una: revisa el bruto antes de pedir.
- El margen cubre recortes, defectos y un error honesto.
- Redondea a unidades enteras: el proveedor rara vez divide.
- Guarda los sobrantes etiquetados; serán el próximo proyecto.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:32900> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Piezas a hacer** = `12.0`
- **Material por pieza (unidades de rendimiento)** = `0.35`
- **Margen de desperdicio (%)** = `17.0`
- **Precio por unidad de espuma y tela** = `36.0`

Salidas:

- **m² a comprar**: `5.0`
- **Costo del material**: `180.0`
- **Material bruto (unidades)**: `4.2`
- **Horas de taller**: `42.0`

```console
$ ./bin/ara3290 demo
Upholstery Project Planner
{"agent": "ara3290", "name": "Upholstery Project Planner", "inputs": [12.0, 0.35, 17.0, 36.0], "result": [5.0, 180.0, 4.2, 42.0]}
$ ./bin/ara3290 calculate 12.0 0.35 17.0 36.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3290","port":32900}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda de planificación, no sustituye la experiencia de taller: rendimientos, pérdidas y precios son tus entradas, y el material real varía. Verifica las cifras críticas con una pieza de prueba antes de comprometer material caro. La moneda no tiene unidad: usa la tuya.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
