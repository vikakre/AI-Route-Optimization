Overview
This repository contains two different artificial intelligence approaches, Greedy Local Search and Q-Learning (Reinforcement Learning), to solve a dynamic, multi-agent traffic routing problem
The goal is to simulate vehicle movement in a small, congested road network and analyze how each algorithm performs in minimizing the total travel time for all vehicles, where travel time is affected by road congestion and intersection delays

Files in this Repository
File Name                          Description                                                                                                                  Algorithm
Greedy.py                          Implements a local search strategy where the vehicle chooses the next node based on a simple distance heuristic              Heuristic/Local Search
A2_QLearning.py                    Implements a Q-learning agent that learns optimal routes through trial and error, adjusting for dynamic road congestion      Reinforcement Learning
