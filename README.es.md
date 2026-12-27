# Organizador de Upcycling de Ropa · ARA 4876

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4876/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4876/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Upcycling de Ropa logo">

**Organizador de upcycling de ropa con fichas, colecciones, registros y reparto de responsabilidades.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Organizador de upcycling de ropa con fichas, colecciones, registros y reparto de responsabilidades. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Todo en su gancho: etiqueta tejidos, patrones y mercería una vez y la preparación deja de comerse la primera media hora en la máquina.
- Haz upcycling desde la tela más fuerte, no el estampado más bonito: mapea manchas y zonas finas primero, luego deja que las costuras viejas sugieran la prenda nueva.
- El progreso es información, no presión: una semana de costura más lenta es un dato para el plan, y el descanso de manos y ojos va antes que la prisa por la prueba.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu armario, tus medidas corporales o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:48760> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Elementos por organizar (prendas de upcycling)** = `26.0`
- **Ya organizados** = `6.5`
- **Organizados por semana** = `2.0`
- **Semanas disponibles** = `6.0`

Salidas:

- **Falta organizar**: `19.5`
- **Necesario por semana**: `3.25`
- **Proyección de organizados**: `18.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4876 demo
Clothing Upcycling Organizer
{"agent": "ara4876", "name": "Clothing Upcycling Organizer", "inputs": [26.0, 6.5, 2.0, 6.0], "result": [19.5, 3.25, 18.5, 25.0]}
$ ./bin/ara4876 calculate 26.0 6.5 2.0 6.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4876","port":48760}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu armario y tus medidas corporales nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo, y las medidas corporales quedan solo en este dispositivo. Respeta los derechos de patrones y diseños; usa patrones comerciales bajo su licencia. Haz upcycling desde la tela más fuerte, no el estampado más bonito: mapea manchas y zonas finas primero, luego deja que las costuras viejas sugieran la prenda nueva.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (48xx · Moda, Textil y Vestuario).
