# Autonomous Navigation via Neuroevolutionary Algorithm

## Overview
This project implements an autonomous navigation system using a neuroevolutionary algorithm. Instead of training a neural network using traditional backpropagation, the network's weights are optimized through evolutionary techniques, enabling an agent to learn efficient navigation in a simulated environment while avoiding obstacles.

## Features
- Autonomous path planning and navigation
- Neuroevolution-based neural network training
- Obstacle detection and avoidance
- Fitness-based population evolution
- Real-time simulation and visualization
- Performance evaluation across generations

## Tech Stack
- Python
- NumPy
- Pygame (Simulation)
- Matplotlib (Visualization)

## How It Works
1. Initialize a population of neural networks.
2. Evaluate each network based on navigation performance.
3. Select the best-performing individuals.
4. Apply crossover and mutation to create a new generation.
5. Repeat until the agent learns an optimal navigation strategy.

## Project Structure
```
Autonomous-Navigation/
├── models/
├── simulation/
├── algorithms/
├── utils/
├── main.py
└── README.md
```

## Installation

```bash
git clone https://github.com/salomikureshi28/GenDrive-main
cd GenDrive-main
pip install -r requirements.txt
```

## Run the Project

cd backend
venv\Scripts\Activate
uvicorn main:app --reload

## Results
The neuroevolutionary algorithm gradually improves the agent's navigation capability over successive generations by maximizing a fitness score based on distance traveled, obstacle avoidance, and goal completion.

## Future Improvements
- Dynamic obstacle handling
- Multi-agent navigation
- 3D simulation environment
- Integration with reinforcement learning
- Real-world robot deployment

