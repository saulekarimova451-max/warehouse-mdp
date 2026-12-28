# Assignment 2. MDP and Dynamic Programming for Warehouse Robot Navigation

**Course:** GOOP 3210, Reinforcement Learning for Big Data  
**Student:** Saule Karimova, BDA-2405  
**Student ID (random seed):** 240597

## About

A robot has to pick up a package and deliver it to the goal on a slippery grid with obstacles and hazards. The task is described as a Markov Decision Process and solved with dynamic programming, written from scratch with NumPy.

## Files

- `Assignment_2_RL_Karimova.ipynb` - code, plots and results
- `Assignment_2_Report_Karimova.pdf` - report
- `requirements.txt` - Python libraries

## My configuration

| N | Obstacles | Hazards | SLIP | Gamma | Hazard reward |
|---|---|---|---|---|---|
| 6 | 7 | 4 | 0.3 | 0.9 | -50 |

## Results

| Method | Sweeps | V(start) |
|---|---|---|
| Random policy | 146 | -35.87 |
| Policy iteration | 832 (5 iterations) | -14.83 |
| Value iteration | 175 | -14.83 |

Both methods find the same policy. With gamma = 0.9 the robot waits near the start, because every route to the package goes next to a hazard. It starts to deliver the package regularly from gamma = 0.95.

## How to run

```
pip install -r requirements.txt
jupyter notebook Assignment_2_RL_Karimova.ipynb
```

## Use of AI tools

Claude (Anthropic) was used to help write and check the code and text.
