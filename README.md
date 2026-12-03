# Kiva warehouse simulation

A simulation of a robotic warehouse: small robots drive under shelving pods,
lift them and bring them to people who pick the products for each order.
It is the same idea Amazon uses with its Kiva (now Amazon Robotics) drives.

The question behind it: **how much do product placement, the number of robots
and the way robots are dispatched change how fast orders get done?**
We answer it by running the warehouse on real order data from the Brazilian
e-commerce shop Olist instead of made-up orders.

![Illustration of a robotic warehouse: orange robots carrying grey shelving pods to picking stations where a worker picks items](docs/img/hero.jpg)

<sub>Illustration generated with GPT image (via Codex). Everything below it comes from the simulation itself.</sub>

## The idea in one picture

In a classic warehouse people walk to the shelves. Here the shelves come to the
people. One order goes through four steps:

![Four steps: the robot drives under a pod and lifts it, carries it along an aisle, a worker picks items at the station, the robot puts the pod back](docs/img/steps.jpg)

1. An order arrives. The system picks a robot and the pod that holds the product.
2. The robot drives under the pod, lifts it and carries it to a picking station.
3. A worker takes the items (6 s per item). Other robots wait in a short queue.
4. The robot returns the pod to its place (or the nearest free one) and takes
   the next job, or goes to charge.

Everything that makes this hard in practice is in the model: robots block each
other in narrow aisles, queues form at the stations, batteries run out, robots
break down.

## What it looks like

The live view (Solara, opens in the browser). The interface is in Polish; the
short glossary is below the picture.

![The simulation's web interface: warehouse map in the middle, controls on the left, live statistics and the order list on the right](docs/img/ui.png)

| On screen | Meaning |
| --- | --- |
| Sterowanie / Ustawienia | controls (reset, play, step) / settings: warehouse, robots, orders, placement, volume |
| Statystyki na żywo | live statistics: orders done, average time per order, battery, station load |
| Czas floty | how the robots spend their time: picking, driving with a pod, driving empty, queues, idle, charging |
| Roboty / Zamówienia na żywo | every robot's state, and every order as it is picked |

Brown squares are pods, numbered squares are robots, blue icons on the edge
(S1, S2) are picking stations and green ones are chargers. With "Pokaż trasy"
switched on you also see each robot's planned route and the cells it has
reserved.

Warehouses are plain JSON files in [`layouts/`](layouts/README.md), so a new
hall is a text drawing, not code. Four of the five included ones:

![Four warehouse layouts: kiva_standard, wide aisles, an L-shaped hall and two halls](docs/img/layouts.png)

## What we found

All numbers below come from `notebooks/porownania.ipynb` (4 simulated hours
per run, several random seeds per setting, Olist orders). Order volume is
given relative to an ordinary day: ×1 is about 70 orders per hour,
×5 a busy day, ×9.5 is Black Friday.

### 1. Traffic rules decide whether the warehouse works at all

With plain shortest-path driving, robots regularly ended up waiting for each
other in a circle until nothing moved. A set of traffic rules removed that:
one-way aisles, empty robots allowed to pass under pods, a limit of robots
heading to one station, keeping the station exit clear and re-planning around
a robot that stopped.

![Bar chart: with the old rules 31% of runs froze at ×1, 50% at ×2 and 100% at ×5 and ×9.5; with the new rules 0% everywhere](docs/img/chart_deadlocks.png)

Old rules: 40 of 54 runs froze. New rules: 0 of 54. This is what a freeze looks
like (the two robots ringed in red block each other, everyone else queues
behind them):

![A deadlock: robots 1 and 16 block each other next to station S2, and robots 2–15 queue behind them](docs/img/deadlock.png)

### 2. Putting popular products near the stations pays off on busy days

ABC placement puts the most-ordered products (class A) on the pods closest to
the stations. On an ordinary day the gain is small. On a busy day it removes
most of the waiting.

![Bar chart: random placement 29 s vs ABC 26 s at ×1; 103 s vs 41 s at ×5](docs/img/chart_placement.png)

| | random | ABC | change |
| --- | --- | --- | --- |
| time per order, ×1 | 29 s | 26 s | −11% |
| time per order, ×5 | 103 s | 41 s | −60% |
| distance per order, ×1 | 47.9 m | 39.5 m | −17% |
| distance per order, ×5 | 53.6 m | 43.1 m | −20% |

The heat maps show why: the darker a pod, the more often it was fetched.

![Heat map of pod use: with random placement busy pods are everywhere; with ABC they cluster next to the stations](docs/img/heat.png)

### 3. About 12 robots are enough for a busy day in this hall

![Line chart: average time per order falls from 85 s (random) and 40 s (ABC) at 8 robots to about 31–36 s at 12 robots and barely changes after that](docs/img/chart_robots.png)

With only 4 robots orders pile up (849–1063 s per order). From 12 robots
on, more robots barely help: an order waits for a robot about 1–2 s, and what
is left is driving and picking.
At Black Friday volume (×9.5) no fleet size keeps up: about 650 orders arrive
per hour and the hall finishes at most about 540, whether with 16 or 32 robots.

### Smaller findings

- **Dispatching.** "Nearest free robot" and "deadline + battery" give the same
  times (35.0 s vs 35.4 s, 16 robots at ×5). Olist deadlines are days away, so within a
  shift the second rule only looks at the battery.
- **Layout.** With ABC placement and 8 robots at ×5 (3 seeds), the L-shaped
  hall and wide aisles are fastest (29 s per order), kiva_standard needs 40 s
  and the two-hall layout 47 s.

## How far to trust it

- **Orders.** The generator is calibrated on Olist 2017 and checked against
  2018: order size, items per line, hour of day and day of week match within
  1 percentage point. Product popularity matches for the top 10 and top 100
  products (the ones that matter for ABC) and is 2.65 pp off for the top 1000.
- **Station queue.** A station on its own matches the M/G/1 queueing formula
  (`tests/test_queueing.py`).
- **Whole warehouse vs queueing theory.** Before the traffic rules the whole
  warehouse also matched the formula in 6 of 8 settings. With the rules it no
  longer does, because the station queue limit changes the arrival process on
  purpose. How to validate this part is still open.
- **Robot parameters** (1.3 m/s, about 2 h of driving per charge, 5 min
  charge) come from published Kiva figures; sources in
  [`docs/zrodla_parametry_robota.md`](docs/zrodla_parametry_robota.md).

Every modelling decision (problem, options, choice, reason) is written down in
[`docs/decyzje_dane_olist.md`](docs/decyzje_dane_olist.md). The docs are in Polish.

## Running it

Needs Python 3.15 and [uv](https://docs.astral.sh/uv/).

```sh
uv sync
uv run data/download_olist.py   # Olist data into data/raw/ (see data/README.md)
make visual                     # live view at http://localhost:8521
make test                       # test suite
make scenarios                  # all scenarios, results in output/scenarios/
```

Without the Olist data the live view falls back to demo orders.
The comparisons above are produced by `notebooks/porownania.ipynb`
(results in `output/porownania/`).

Other `make` targets: `record` (one run to CSV/JSON), `baseline` (quick
benchmark), `olist_report`, `olist_validation`, `olist_plots`,
`queue_validation`, `run_visual_olist` (live view on port 8522).

## For developers

**Model.** Agent-based, built on [Mesa](https://mesa.readthedocs.io/), with a
1-second time step. The hall is a grid. Robots plan routes with A* and reserve
the next few cells ahead of them (fewer when following another robot, so
convoys can form), so two robots never move into the same cell. Robots carrying pods cannot pass under other pods,
empty ones can. Stations have queues, robots have batteries and can fail
(mean time to failure and repair time are parameters).

Main knobs: `TrafficParams`, `AssignmentParams` and the robot and station
parameters in `src/core/config.py`. `src/experiments/build.py`
(`make_warehouse`) builds a configured warehouse in one call, which is what the
notebooks and runners use.

| Part | Where |
| --- | --- |
| Model: grid, robots, A* routes, cell reservations, queues, charging, failures, metrics | `src/core/`, `src/agents/`, `src/pipeline/`, `src/environment/`, `src/metrics/` |
| Dispatching: nearest robot, deadline + battery | `src/strategies/assignment.py` |
| Placement: random, ABC, return to nearest free slot | `src/strategies/placement.py` |
| Olist data and order generator | `src/data/olist.py`, `src/orders/olist_generator.py` |
| Validation: generator on 2018 data, queueing theory | `runners/olist_validation.py`, `runners/queue_validation.py`, `src/validation/` |
| Experiments: scenarios with confidence intervals, comparisons | `src/experiments/`, `runners/run_scenarios.py`, `notebooks/porownania.ipynb` |
| Live view: SVG map, live stats and orders | `src/visualization/` |
| Warehouse layouts from JSON | `layouts/`, `src/environment/layout_io.py` |

The original project brief is in `topic/deliverable1.txt`.

## Status

Done: everything in the project brief, including charging, failures, both
dispatching rules, Olist orders and deadlock-free traffic up to ×5.

Open:

- rare deadlocks at Black Friday volume (1 of 60 runs in the fleet-size sweep);
- validation of the whole warehouse against queueing theory after the traffic rules;
- "urgent orders" for the failure scenario: Olist deadlines are days long, so
  we still need to decide what urgent means within one shift.

<sub>Maps, heat maps and charts are rendered from the simulation (`render_svg` in
`src/visualization/svg.py`, matplotlib); the two illustrations at the top were
generated with GPT image through Codex.</sub>
