# Connect 4 – Web Version (Flask + Bootstrap)

A Connect 4 game with a proper web interface. The AI uses Minimax with alpha-beta pruning. Built with Flask on the backend and Bootstrap + vanilla JS on the frontend.

---

## How to Run

**1. Install Flask**
```
pip install flask
```

**2. Start the server**
```
python app.py
```

**3. Open your browser**
```
http://127.0.0.1:5000
```

---

## File Structure

```
connect4_web/
├── app.py              ← Flask server (API endpoints)
├── game.py             ← Board logic
├── ai.py               ← Minimax algorithm
├── requirements.txt    ← Just "flask"
└── templates/
    └── index.html      ← Frontend (HTML + Bootstrap + JS)
```

---

## How It Works

- Frontend sends the current board state + chosen column to `/move` as JSON
- Backend runs the human move, then the AI move, and sends back the updated board
- Frontend re-renders the board and shows the result
- Score is tracked in the browser across games

---

## Features

- Click the ▼ arrows to drop your piece
- Score tracker (You / Draws / AI)
- Drop animation for pieces
- AI thinking indicator
- New Game button

---

## What I Learned

- How to build a simple REST API with Flask
- How to pass game state between frontend and backend using JSON
- Connecting a Python AI algorithm to a real web interface
