<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MathQuest: Duel Angka</title>
    <style>
        :root {
            --primary: #6366f1;
            --secondary: #4f46e5;
            --bg: #f8fafc;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg);
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            color: #1e293b;
        }

        .game-container {
            background: white;
            padding: 2rem;
            border-radius: 24px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            text-align: center;
            width: 90%;
            max-width: 400px;
        }

        .score-board {
            font-size: 1.2rem;
            font-weight: bold;
            color: var(--primary);
            margin-bottom: 1rem;
        }

        .question {
            font-size: 3.5rem;
            font-weight: 800;
            margin: 1.5rem 0;
            color: var(--secondary);
            animation: bounce 0.5s ease;
        }

        input {
            width: 80%;
            padding: 1rem;
            font-size: 1.5rem;
            border: 3px solid #e2e8f0;
            border-radius: 12px;
            text-align: center;
            outline: none;
            transition: border-color 0.3s;
        }

        input:focus {
            border-color: var(--primary);
        }

        button {
            margin-top: 1.5rem;
            background: var(--primary);
            color: white;
            border: none;
            padding: 1rem 2rem;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 12px;
            cursor: pointer;
            width: 100%;
            transition: transform 0.1s;
        }

        button:active {
            transform: scale(0.95);
        }

        @keyframes bounce {
            0% { transform: scale(0.8); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        .feedback {
            margin-top: 1rem;
            height: 20px;
            font-weight: bold;
        }
    </style>
</head>
<body>

<div class="game-container">
    <div class="score-board">Skor: <span id="score">0</span></div>
    <div class="question" id="question">? + ?</div>
    
    <input type="number" id="answer" placeholder="Jawaban..." autofocus>
    
    <button onclick="checkAnswer()">SERANG!</button>
    <div class="feedback" id="feedback"></div>
</div>

<script>
    let score = 0;
    let correctAnswer = 0;

    function generateQuestion() {
        const n1 = Math.floor(Math.random() * 15) + 1;
        const n2 = Math.floor(Math.random() * 15) + 1;
        correctAnswer = n1 + n2;
        
        document.getElementById('question').innerText = `${n1} + ${n2}`;
        document.getElementById('answer').value = '';
        document.getElementById('answer').focus();
    }

    function checkAnswer() {
        const userAnswer = parseInt(document.getElementById('answer').value);
        const feedback = document.getElementById('feedback');
        
        if (userAnswer === correctAnswer) {
            score += 10;
            document.getElementById('score').innerText = score;
            feedback.innerText = "TEPAT! ✨";
            feedback.style.color = "#22c55e";
            
            // Animasi ganti soal
            setTimeout(generateQuestion, 500);
        } else {
            feedback.innerText = "COBA LAGI! ❌";
            feedback.style.color = "#ef4444";
        }
    }

    // Biar bisa tekan "Enter" untuk jawab
    document.getElementById('answer').addEventListener('keypress', function (e) {
        if (e.key === 'Enter') {
            checkAnswer();
        }
    });

    // Jalankan soal pertama saat loading
    generateQuestion();
</script>

</body>
</html>
