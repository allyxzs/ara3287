# Afiação de ferramentas · Controle de estoque · ARA 3287

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Controla cobertura de estoque de pedra abrasiva, ponto de reposição e tamanho do pedido numa oficina de afiação de ferramentas.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Controla cobertura de estoque de pedra abrasiva, ponto de reposição e tamanho do pedido numa oficina de afiação de ferramentas. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Reponha ao atingir o ponto, não quando a prateleira esvaziar.
- Prazo é a promessa do fornecedor; segurança é o seu seguro.
- Conte o estoque no mesmo dia da semana; ritmo vence precisão.
- Estoque parado prende dinheiro da bancada: peça menos, mais vezes.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:32870> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Estoque atual (stones)** = `40.0`
- **Uso por semana** = `6.0`
- **Prazo do fornecedor (semanas)** = `2.0`
- **Cobertura de segurança (semanas)** = `1.0`

Saídas:

- **Semanas de cobertura**: `6.67`
- **Ponto de reposição**: `18.0`
- **Pedido sugerido (stones)**: `2.0`
- **Valor em risco**: `432.0`

```console
$ ./bin/ara3287 demo
Tool Sharpening Stock Keeper
{"agent": "ara3287", "name": "Tool Sharpening Stock Keeper", "inputs": [40.0, 6.0, 2.0, 1.0], "result": [6.67, 18.0, 2.0, 432.0]}
$ ./bin/ara3287 calculate 40.0 6.0 2.0 1.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3287","port":32870}` |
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
