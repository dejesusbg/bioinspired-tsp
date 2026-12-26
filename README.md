<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="155" alt="tsp">
  </picture>
</h1>

<p align="center"><b>Visit 59 cities by the shortest route, and come back home.</b><br>Three ways to solve it, two of them borrowed from nature.</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/demo-dark.png">
    <img src="design/demo.png" width="640" alt="The routes from one quick run on 59 cities. Simulated annealing: 1145. Ant colony: 1129. Christofides: 1132.">
  </picture>
</p>


This is the travelling salesperson problem. It sounds easy, but with 59 cities there are too many routes to try them all. So each method
looks for a very good one instead.

## The three ways

- **Like cooling metal** (simulated annealing). It starts with a random route and changes it bit by bit. At first it accepts bad changes. As it "cools down", it gets picky.
- **Like ants looking for food** (ant colony). Many ants walk at once and leave a trail. Short routes get stronger trails, so more ants follow them.
- **Like a mathematician** (Christofides). It builds one route with rules, and it's never more than 1.5 times longer than the best one.

## What I found

These are the best routes saved in [`run.txt`](run.txt). Shorter is better:

| Method | Best route | How it got there |
|---|---|---|
| Simulated annealing | **1061** | After adjusting its settings |
| Ant colony | 1076 | After adjusting its settings |
| Christofides | 1132 | First try, in 0.03 seconds |

- **Settings matter more than the method.** With quick settings, 30 runs averaged 1253 for simulated annealing and 1639 for the ants.
- **Christofides beats both of those averages** with nothing to adjust.
- **With good settings, nature wins,** but you have to find them first.

## Get it

You need [Python 3](https://www.python.org/downloads/). Then:

```sh
git clone https://github.com/dejesusbg/bioinspired-tsp.git && cd bioinspired-tsp
pip install numpy matplotlib networkx
python main.py
```

## How to use it

1. **Run it.** It tells you what it's doing, in Spanish.
2. **Close each chart** when you've seen it. It waits for you before it goes on, and saves almost all of them as pictures.
3. **To use your own cities,** change `data/wg59.txt`. Write one city per line: two numbers, separated by a space.

## Questions

**Why do I get different numbers?** The first two methods use chance, so every run is a little different.

**How do I run only one part?** At the end of [`main.py`](main.py), put a `#` before the parts you don't want.

**Which cities are they?** 59 cities in West Germany, from a well-known test set.

## Want to help?

Each method is one short file in [`algorithms`](algorithms). [Open an issue](https://github.com/dejesusbg/bioinspired-tsp/issues) if you find a mistake, or a shorter route.

[MIT license](LICENSE)
