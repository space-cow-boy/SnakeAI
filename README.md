# Snake AI with PyTorch

This project trains an AI agent to play Snake using a Deep Q-Learning approach. The game is rendered with Pygame, while the agent learns from game states, rewards, and experience replay.

## What I learned

- How to represent a game as states, actions, rewards, and terminal states.
- How to build a small neural network that estimates Q-values for possible actions.
- How an epsilon-greedy policy balances random exploration with choosing the best predicted action.
- How replay memory and mini-batches help train from previous experiences.
- How to calculate a Q-learning target and update a model using a loss function and optimizer.
- How to connect a training loop to a real-time game and track scores over time.

## Technologies

- **Python** for the game and training logic.
- **PyTorch** for the Q-network and optimization.
- **Pygame** for the Snake environment and game window.
- **NumPy** for state vectors and action comparisons.
- **Matplotlib** and **IPython** for displaying training scores.

## Techniques

- **Deep Q-Learning:** a fully connected network maps an 11-value state to Q-values for three relative actions: straight, turn right, or turn left.
- **State encoding:** danger in the three relative directions, current direction, and food position are represented as features.
- **Epsilon-greedy exploration:** the agent sometimes chooses a random action and otherwise selects the action with the highest predicted Q-value.
- **Experience replay:** transitions are stored in a bounded memory and sampled to train the model.
- **Reward-based learning:** the agent receives rewards for finding food and penalties for ending a game; the trainer uses a one-step Q-learning target and mean squared error.

## Setup and run

On Windows, use standard 64-bit CPython (not an MSYS2/MinGW Python build), then create an environment and install the dependencies:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python agent.py
```

Training continues across games until the game window is closed. The best model is saved under `model/`.

## Tutorial reference

[Teach AI To Play Snake! Reinforcement Learning With PyTorch and Pygame](https://www.youtube.com/watch?v=L8ypSXwyBds&t=5401s)
