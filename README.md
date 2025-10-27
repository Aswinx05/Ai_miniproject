# 🐦 Flappy Bird with AI Agent using Reinforcement Learning

This project implements an **AI Agent** that learns to play the classic **Flappy Bird** game using **Reinforcement Learning (PPO algorithm)**.  
The agent improves its gameplay over time by learning from trial and error, similar to how humans do.

---

## 🎯 Project Overview

- **Title:** Flappy Bird with AI Agent using Reinforcement Learning  
- **Algorithm Used:** Proximal Policy Optimization (PPO)  
- **Frameworks:** Gymnasium (formerly Gym), Stable-Baselines3, Pygame  
- **Language:** Python  
- **Goal:** To train an AI agent that can play Flappy Bird autonomously and improve performance through experience.

---

## 🧠 How It Works

1. The game environment is built using **Pygame** and follows the Gym/Gymnasium interface.
2. The **agent** observes the game state — including bird position, velocity, and pipe location.
3. Using **PPO (Proximal Policy Optimization)** from **Stable-Baselines3**, the agent learns the best policy to survive longer.
4. The trained model is saved and then used to **autonomously play** the game.

---

## 🗂️ Project Structure
📂 FlappyBird-AI

├── flappy.py # Game environment (Pygame + Gymnasium)

├── train_agent.py # Script to train the PPO agent

├── play_agent.py # Script to watch the trained AI play

├── bird.png # Bird sprite for the game

├── requirements.txt # Python dependencies

└── models/ # Folder to store trained models


🚀 Training the AI Agent

To start training the agent:

python train_agent.py


This will:

Initialize the Flappy Bird environment

Train the PPO model for the specified timesteps

Save the trained model as flappybird_ppo.zip inside the models/ directory

🧩 Note: You can adjust the total training timesteps in train_agent.py for longer learning sessions.

🎮 Watching the AI Play

After training is complete, run:

python play_agent.py


This will:

Load the trained model

Render the game window

Let the AI play automatically

🏆 Features

✅ Animated gameplay using Pygame
✅ Real-time score display
✅ AI training with Stable-Baselines3 (PPO)
✅ Smooth environment with Gymnasium
✅ Self-learning agent that improves over time

📊 Results

| Metric             | Description                                    |
| ------------------ | ---------------------------------------------- |
| Average Score      | Increases over multiple training runs          |
| Learning Algorithm | PPO (Proximal Policy Optimization)             |
| Performance        | Consistent improvement with training timesteps |


🖼️ Screenshots








🧩 Technologies Used

Python 3.11+

Gymnasium

Stable-Baselines3

Pygame

NumPy

🧠 Future Enhancements

Add background music and sound effects 🎵

Implement deep convolutional models for pixel-based learning 🧩

Use recurrent networks (LSTM) for long-term action prediction

Train longer for even better performance



👨‍💻 Author

Aswin Ananth S
AI & ML Enthusiast | Mini Project on Reinforcement Learning

  📧aswinananth5@gmail.com
