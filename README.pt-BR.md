# Tapeçaria · Planejador de projeto · ARA 3290

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planeja quanto espuma e tecido um projeto de tapeçaria precisa, com margem de perda e custo.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planeja quanto espuma e tecido um projeto de tapeçaria precisa, com margem de perda e custo. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Meça duas vezes, corte uma: confira o bruto antes de pedir.
- A margem de perda cobre retalhos, defeitos e um erro honesto.
- Arredonde para unidades inteiras: fornecedor raramente divide.
- Guarde sobras etiquetadas; viram o próximo projeto pequeno.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:32900> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Peças a fazer** = `12.0`
- **Material por peça (unidades de rendimento)** = `0.35`
- **Margem de perda (%)** = `17.0`
- **Preço por unidade de espuma e tecido** = `36.0`

Saídas:

- **m² a comprar**: `5.0`
- **Custo do material**: `180.0`
- **Material bruto (unidades)**: `4.2`
- **Horas de bancada**: `42.0`

```console
$ ./bin/ara3290 demo
Upholstery Project Planner
{"agent": "ara3290", "name": "Upholstery Project Planner", "inputs": [12.0, 0.35, 17.0, 36.0], "result": [5.0, 180.0, 4.2, 42.0]}
$ ./bin/ara3290 calculate 12.0 0.35 17.0 36.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3290","port":32900}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

É um auxílio de planejamento, não substitui a experiência de bancada: rendimentos, perdas e preços são suas entradas, e material real varia. Confira números críticos numa peça de teste antes de comprometer estoque caro. A moeda é sem unidade — use a sua.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
