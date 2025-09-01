<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tic Tac Toe</title>
  <style>
    body {
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      min-height: 100vh; background: #0f172a; color: #e2e8f0; font-family: system-ui;
    }
    h1 { margin-bottom: 10px; }
    .board {
      display: grid; grid-template-columns: repeat(3, 100px);
      gap: 5px; margin: 20px 0;
    }
    .cell {
      width: 100px; height: 100px; font-size: 2rem;
      display: flex; align-items: center; justify-content: center;
      background: #1e293b; border-radius: 8px; cursor: pointer;
      transition: background 0.2s;
    }
    .cell:hover { background: #334155; }
    .disabled { pointer-events: none; }
    .controls { margin-top: 10px; }
    button { margin: 0 5px; padding: 8px 14px; border: none; border-radius: 6px; cursor: pointer; font-weight: 600; }
    button:hover { opacity: 0.9; }
    .primary { background: #6366f1; color: white; }
    .secondary { background: #64748b; color: white; }
  </style>
</head>
<body>
  <h1>Tic Tac Toe</h1>
  <div id="status">Player X's turn</div>
  <div class="board" id="board"></div>
  <div class="controls">
    <button class="primary" onclick="restartGame()">Restart</button>
    <button class="secondary" onclick="toggleMode()">Mode: 2 Players</button>
  </div>

  <script>
    const boardEl = document.getElementById('board');
    const statusEl = document.getElementById('status');
    const modeBtn = document.querySelector('.secondary');

    let board = Array(9).fill(null);
    let currentPlayer = 'X';
    let gameOver = false;
    let vsComputer = false;

    const winningCombos = [
      [0,1,2],[3,4,5],[6,7,8],
      [0,3,6],[1,4,7],[2,5,8],
      [0,4,8],[2,4,6]
    ];

    function createBoard() {
      boardEl.innerHTML = '';
      board = Array(9).fill(null);
      gameOver = false;
      currentPlayer = 'X';
      statusEl.textContent = "Player X's turn";
      board.forEach((_, i) => {
        const cell = document.createElement('div');
        cell.classList.add('cell');
        cell.addEventListener('click', () => makeMove(i));
        boardEl.appendChild(cell);
      });
    }

    function makeMove(i) {
      if (board[i] || gameOver) return;
      board[i] = currentPlayer;
      boardEl.children[i].textContent = currentPlayer;

      if (checkWin(currentPlayer)) {
        statusEl.textContent = `Player ${currentPlayer} Wins! 🎉`;
        gameOver = true;
        return;
      }

      if (board.every(cell => cell)) {
        statusEl.textContent = "It's a Draw!";
        gameOver = true;
        return;
      }

      currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
      statusEl.textContent = `Player ${currentPlayer}'s turn`;

      if (vsComputer && currentPlayer === 'O' && !gameOver) {
        setTimeout(computerMove, 500);
      }
    }

    function computerMove() {
      // Simple AI: try to win, else block, else random
      let move = findBestMove();
      makeMove(move);
    }

    function findBestMove() {
      // Check win move
      for (let combo of winningCombos) {
        const [a,b,c] = combo;
        const values = [board[a], board[b], board[c]];
        if (values.filter(v => v==='O').length === 2 && values.includes(null)) {
          return combo[values.indexOf(null)];
        }
      }
      // Check block move
      for (let combo of winningCombos) {
        const [a,b,c] = combo;
        const values = [board[a], board[b], board[c]];
        if (values.filter(v => v==='X').length === 2 && values.includes(null)) {
          return combo[values.indexOf(null)];
        }
      }
      // Else random
      const available = board.map((v,i) => v ? null : i).filter(v=>v!==null);
      return available[Math.floor(Math.random() * available.length)];
    }

    function checkWin(player) {
      return winningCombos.some(combo =>
        combo.every(i => board[i] === player)
      );
    }

    function restartGame() {
      createBoard();
    }

    function toggleMode() {
      vsComputer = !vsComputer;
      modeBtn.textContent = vsComputer ? 'Mode: Vs Computer' : 'Mode: 2 Players';
      restartGame();
    }

    createBoard();
  </script>
</body>
</html>
