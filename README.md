# Learn to Fly: a neuroevolution agent for Flappy Bird

https://github.com/user-attachments/assets/1dd3d13a-9f68-467a-b4c1-15607251f5bd

*The first three generations crash within about ten seconds. In the fourth, one bird learns to fly through the gaps and passes more than 60 pipes before the recording ends. Also posted on [LinkedIn](https://www.linkedin.com/posts/paulmridul-mp_artificialneuralnetworks-ugcPost-6791406730317307904-OSsa/) (April 2021).*

A population of 60 birds learns to play a Flappy Bird clone. Each bird is controlled by a small neural network written from scratch in NumPy, and the networks are improved by a genetic algorithm. There is no training data and no backpropagation.

## How it works

### The neural network

Every bird has its own network with 2 inputs, 5 hidden neurons and 1 output. Both layers use the sigmoid function, and there are no bias terms.

| Input | Meaning |
|---|---|
| Horizontal distance | From the bird to the right edge of the next pipe |
| Vertical distance | From the bird to the centre of the gap in that pipe |

Both inputs are scaled to the range 0.01 to 1. On every frame the bird runs its network and flaps if the output is above 0.5.

### The genetic algorithm

All 60 birds play at the same time. When the last one dies, the next generation is built.

1. **Score each bird.** Fitness is the time the bird survived in milliseconds. A bird that hit a pipe loses one point for every pixel between it and the centre of the gap.
2. **Keep the best.** The top 20% (12 birds) go to the next generation unchanged.
3. **Keep some variety.** The other 48 birds are mutated, and 12 of them, picked at random, are kept.
4. **Breed the rest.** The remaining 36 places are filled with children of two different birds from the top 12. Each child has a 40% chance of being mutated.

**Crossover:** a child takes half of its input-to-hidden weights from each parent, at random positions. Its hidden-to-output weights are copied from the second parent.

**Mutation:** each weight has a 20% chance of being replaced by a new random value between -0.5 and 0.5.

### On screen

| Label | Meaning |
|---|---|
| FPS | Frames per second |
| Game Time | Seconds since the current generation started |
| Score | Pipes passed by the current generation |
| Highest Score | Best score of any generation in this run |
| Iterations | Generation number |
| Birds alive | Birds still flying in the current generation |

## Run it

```
git clone https://github.com/aceC0der/ai_games.git
cd ai_games
pip install pygame numpy scipy
python main.py
```

Press any key or close the window to stop. Nothing is saved, so every run starts again from random weights.

Checked in December 2026 with Python 3.13, pygame 2.6, NumPy 2.5 and SciPy 1.18.

## Files

| File | What it does |
|---|---|
| [`main.py`](main.py) | Game loop, scoring and the on-screen labels |
| [`bird.py`](bird.py) | Bird physics, the network inputs, fitness, and building the next generation |
| [`nnet.py`](nnet.py) | The neural network, crossover and mutation |
| [`pipe.py`](pipe.py) | Pipe creation and movement |
| [`defs.py`](defs.py) | All settings: window size, physics, population size, network size, mutation rates |
| `BG.png`, `Pipe.png`, `Robin.png` | Background, pipe and bird images |

## Settings

These are in `defs.py`.

| Setting | Value | Meaning |
|---|---|---|
| `GENERATION_SIZE` | 60 | Birds per generation |
| `NNET_INPUT`, `NNET_HIDDEN`, `NNET_OUTPUTS` | 2, 5, 1 | Network size |
| `JUMP_CHANCE` | 0.5 | The bird flaps when the network output is above this value |
| `MUTATION_CUT_OFF` | 0.2 | Share of birds kept unchanged |
| `MUTATION_BAD_TO_KEEP` | 0.2 | Share of the population taken at random from the other birds |
| `MUTATION_WEIGHT_MODIFY_CHANCE` | 0.2 | Chance that a weight is replaced during mutation |
| `MUTATION_MODIFY_CHANCE_LIMIT` | 0.4 | Chance that a child is mutated |
| `MUTATION_ARRAY_MIX_PERC` | 0.5 | Share of weights a child takes from the second parent |
| `PIPE_GAP_SIZE` | 160 | Height of the gap in pixels |

## Libraries

- pygame
- NumPy
- SciPy

## Reference

[YouTube tutorial playlist](https://www.youtube.com/playlist?list=PLZ1QII7yudbebDQ1Kiqdh1LNz6PavcptO)
