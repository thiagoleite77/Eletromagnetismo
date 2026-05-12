# Step-Down Transformer Simulator | Simulador de Transformador Abaixador
<img width="1882" height="897" alt="image" src="https://github.com/user-attachments/assets/9380fd06-606c-4366-80d5-c4c389054b6e" />

---

# English

## About the Project

This project was developed for the Electromagnetism course with the purpose of simulating the design and calculation of a step-down transformer using electrical and electromagnetic concepts.

The selected exercise was:

> Design a step-down transformer from 127V to 12V capable of supporting a current of 2A on the secondary winding.

---

## Implemented Calculations

The application automatically calculates:

- Secondary power
- Primary power
- Core cross-sectional area
- Standard core selection
- Number of laminations
- Primary winding turns
- Secondary winding turns
- Primary current
- Primary wire section
- Secondary wire section
- Transformation ratio

---

## Technologies Used

- HTML5
- CSS3
- JavaScript

---

## Features

- Modern and responsive interface
- Visual transformer simulation
- Dynamic circuit update
- Real-time simulation
- Automatic calculations
- Standard transformer core table
- Automatic identification:
  - Step-down transformer
  - Step-up transformer
  - Isolation transformer

---

## Project Structure

```bash
project-transformer/
│
├── index.html
├── style.css
└── README.md


How to Run
Clone this repository:
git clone https://github.com/your-user/your-repository.git
Open the project folder.
Run:
index.html

or use:

Live Server extension for VSCode
Equations Used
Secondary Power
Ps = Vs × Is
Primary Power
Pp = Ps ÷ efficiency
Core Cross Section
S = √Pp ÷ 0.8
Primary Turns
Np = (10⁸ × Vp) ÷ (4.44 × f × S × B)
Secondary Turns
Ns = (Vs × Np) ÷ Vp
Developers

Thiago Leite de Souza
