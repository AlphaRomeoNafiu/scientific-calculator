<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>sciCAL · AI scientific calculator</title>
  <!-- Google Font & clean style -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Inter', sans-serif;
    }
    body {
      background: linear-gradient(145deg, #0c0f17 0%, #1a1e2a 100%);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 1.5rem;
    }
    .app-container {
      max-width: 1200px;
      width: 100%;
      display: flex;
      flex-direction: row;
      gap: 1.8rem;
      flex-wrap: wrap;
      justify-content: center;
    }
    /* ----- SCIENTIFIC CALCULATOR PANEL ----- */
    .calculator {
      flex: 2;
      min-width: 580px;
      background: rgba(22, 26, 35, 0.85);
      backdrop-filter: blur(12px);
      border-radius: 2.5rem;
      padding: 2rem 1.8rem;
      box-shadow: 0 25px 40px -10px rgba(0,0,0,0.45),
                  inset 0 1px 4px rgba(255,255,255,0.08);
      border: 1px solid rgba(255,255,255,0.06);
    }
    .display-area {
      background: #0b0d12;
      border-radius: 1.5rem;
      padding: 1.5rem 1.8rem;
      margin-bottom: 1.8rem;
      box-shadow: inset 0 6px 8px rgba(0,0,0,0.5), inset 0 -2px 5px rgba(255,255,255,0.03);
      border: 1px solid #2e333d;
    }
    #expression {
      width: 100%;
      background: transparent;
      border: none;
      outline: none;
      color: #a9b7d4;
      font-size: 1.1rem;
      font-weight: 500;
      letter-spacing: 0.3px;
      text-align: right;
      white-space: nowrap;
      overflow-x: auto;
      padding-bottom: 0.4rem;
      border-bottom: 1px dashed #3a4050;
      margin-bottom: 0.4rem;
      font-family: 'Inter', monospace;
    }
    #result {
      width: 100%;
      background: transparent;
      border: none;
      outline: none;
      color: #f0f5fa;
      font-size: 2.2rem;
      font-weight: 700;
      text-align: right;
      font-family: 'Inter', monospace;
      letter-spacing: 1px;
      word-wrap: break-word;
    }
    .func-hint {
      display: flex;
      justify-content: space-between;
      color: #6e7c9c;
      font-size: 0.75rem;
      font-weight: 600;
      text-transform: uppercase;
      margin-bottom: 0.2rem;
      padding: 0 0.2rem;
    }
    .func-hint span {
      background: rgba(58, 70, 104, 0.4);
      padding: 0.2rem 0.8rem;
      border-radius: 20px;
      border: 1px solid #363d51;
    }
    .keys {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 0.7rem;
    }
    .btn {
      background: #1d212b;
      border: none;
      border-radius: 1rem;
      padding: 0.9rem 0.2rem;
      font-size: 1.1rem;
      font-weight: 600;
      color: #dfe6f0;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: 0.1s ease;
      box-shadow: 0 8px 0 #0c0e11, 0 6px 12px black;
      border-top: 1px solid #4f5663;
      border-bottom: 2px solid #13161c;
      cursor: pointer;
      user-select: none;
    }
    .btn:active {
      transform: translateY(6px);
      box-shadow: 0 2px 0 #0c0e11, 0 6px 12px black;
    }
    .btn-func {
      background: #2b313e;
      color: #b3e4ff;
      font-weight: 600;
      border-top: 1px solid #63738b;
    }
    .btn-const {
      background: #252c3d;
      color: #ffd98c;
      border-top: 1px solid #7f8fa0;
    }
    .btn-oper {
      background: #2d3345;
      color: #ffb58a;
      font-size: 1.2rem;
    }
    .btn-equal {
      background: #3a5f8b;
      color: white;
      font-size: 1.4rem;
      border-top: 1px solid #8ab3ff;
      grid-column: span 2;
    }
    .btn-clear {
      background: #3e2a3a;
      color: #ffb4b4;
      border-top: 1px solid #b57676;
    }
    /* ----- AI SMART PANEL ----- */
    .ai-panel {
      flex: 1.2;
      min-width: 320px;
      background: rgba(18, 22, 30, 0.9);
      backdrop-filter: blur(12px);
      border-radius: 2rem;
      padding: 1.8rem 1.6rem;
      box-shadow: 0 25px 40px -10px rgba(0,0,0,0.5);
      border: 1px solid rgba(255,255,255,0.05);
      display: flex;
      flex-direction: column;
    }
    .ai-header {
      display: flex;
      align-items: center;
      gap: 0.6rem;
      margin-bottom: 1.8rem;
      color: #b6d0ff;
      font-weight: 600;
      font-size: 1.3rem;
      border-bottom: 1px solid #354052;
      padding-bottom: 1rem;
    }
    .ai-header i {
      font-size: 1.8rem;
      background: #2a3f5e;
      padding: 0.4rem;
      border-radius: 14px;
    }
    .ai-input-area {
      display: flex;
      flex-direction: column;
      gap: 1.2rem;
    }
    #aiQuestion {
      background: #0e121b;
      border: 1px solid #2f3a4b;
      border-radius: 1.4rem;
      padding: 1.2rem 1.4rem;
      color: #eef5ff;
      font-size: 1rem;
      resize: vertical;
      outline: none;
      font-weight: 400;
      line-height: 1.5;
      box-shadow: inset 0 2px 8px rgba(0,0,0,0.6);
    }
    #aiQuestion:focus {
      border-color: #5f9eff;
      background: #0c101a;
    }
    .ai-actions {
      display: flex;
      gap: 0.8rem;
      flex-wrap: wrap;
    }
    .ai-btn {
      background: #25415d;
      border: none;
      padding: 0.8rem 1.5rem;
      border-radius: 3rem;
      color: white;
      font-weight: 600;
      font-size: 0.95rem;
      display: flex;
      align-items: center;
      gap: 0.4rem;
      border-top: 1px solid #678bb0;
      border-bottom: 2px solid #0f1a24;
      cursor: pointer;
      transition: 0.1s ease;
      box-shadow: 0 6px 0 #0f1a24;
    }
    .ai-btn:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #0f1a24;
    }
    .ai-btn.reset {
      background: #373d4a;
      border-top: 1px solid #6e7688;
    }
    #aiAnswer {
      background: #0d121c;
      border-radius: 1.4rem;
      padding: 1.4rem;
      margin-top: 1.2rem;
      border: 1px solid #2e4057;
      color: #cde2ff;
      font-size: 1rem;
      line-height: 1.6;
      min-height: 140px;
      box-shadow: inset 0 2px 6px black;
      overflow-y: auto;
    }
    .answer-label {
      color: #96bcf5;
      font-weight: 600;
      margin-bottom: 0.5rem;
      display: flex;
      align-items: center;
      gap: 0.3rem;
    }
    #aiAnswerText {
      white-space: pre-wrap;
      word-break: break-word;
    }
    .example-prompts {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-top: 0.8rem;
      color: #8f9fb4;
      font-size: 0.8rem;
    }
    .example-tag {
      background: #1f2a39;
      padding: 0.3rem 1rem;
      border-radius: 30px;
      border: 1px solid #465e7c;
      cursor: pointer;
      transition: 0.1s;
    }
    .example-tag:hover {
      background: #2e405b;
      color: white;
    }
    @media (max-width: 950px) {
      .app-container { flex-direction: column; align-items: center; }
      .calculator { min-width: auto; width: 100%; }
      .ai-panel { width: 100%; }
    }
  </style>
</head>
<body>
<div class="app-container">
  <!-- ========== SCIENTIFIC CALCULATOR MODULE ========== -->
  <div class="calculator">
    <div class="display-area">
      <div class="func-hint">
        <span>⚡ scientific mode (rad)</span>
        <span id="calc-memory-indicator">Ans: 0</span>
      </div>
      <div id="expression">0</div>
      <input type="text" id="result" readonly value="0" tabindex="-1">
    </div>
    <div class="keys">
      <!-- row1 -->
      <button class="btn btn-clear" id="clearAll">AC</button>
      <button class="btn btn-clear" id="backspace">⌫</button>
      <button class="btn btn-const" id="const-pi">π</button>
      <button class="btn btn-const" id="const-e">e</button>
      <button class="btn btn-func" id="left-paren">(</button>
      <button class="btn btn-func" id="right-paren">)</button>
      <!-- row2 -->
      <button class="btn btn-func" id="func-pow">x^y</button>
      <button class="btn btn-func" id="func-sqrt">√</button>
      <button class="btn btn-func" id="func-cbrt">∛</button>
      <button class="btn btn-func" id="func-log">log₁₀</button>
      <button class="btn btn-func" id="func-ln">ln</button>
      <button class="btn btn-func" id="func-exp">e^x</button>
      <!-- row3 -->
      <button class="btn btn-func" id="func-sin">sin</button>
      <button class="btn btn-func" id="func-cos">cos</button>
      <button class="btn btn-func" id="func-tan">tan</button>
      <button class="btn btn-func" id="func-asin">asin</button>
      <button class="btn btn-func" id="func-acos">acos</button>
      <button class="btn btn-func" id="func-atan">atan</button>
      <!-- row4 -->
      <button class="btn btn-func" id="func-fact">x!</button>
      <button class="btn btn-func" id="func-percent">%</button>
      <button class="btn btn-const" id="const-rand">rand</button>
      <button class="btn btn-oper" id="op-div">÷</button>
      <button class="btn btn-oper" id="op-mul">×</button>
      <button class="btn btn-oper" id="op-sub">−</button>
      <!-- row5 -->
      <button class="btn" id="num-7">7</button>
      <button class="btn" id="num-8">8</button>
      <button class="btn" id="num-9">9</button>
      <button class="btn btn-func" id="func-abs">|x|</button>
      <button class="btn btn-func" id="func-round">round</button>
      <button class="btn btn-oper" id="op-add">+</button>
      <!-- row6 -->
      <button class="btn" id="num-4">4</button>
      <button class="btn" id="num-5">5</button>
      <button class="btn" id="num-6">6</button>
      <button class="btn btn-func" id="func-square">x²</button>
      <button class="btn btn-func" id="func-tenpow">10ˣ</button>
      <button class="btn btn-func" id="func-ans">Ans</button>
      <!-- row7 -->
      <button class="btn" id="num-1">1</button>
      <button class="btn" id="num-2">2</button>
      <button class="btn" id="num-3">3</button>
      <button class="btn btn-func" id="func-recip">1/x</button>
      <button class="btn btn-func" id="func-mod">mod</button>
      <button class="btn btn-equal" id="btn-equal" style="grid-column: span 2;">=</button>
      <!-- row8 -->
      <button class="btn" id="num-0">0</button>
      <button class="btn" id="dot">.</button>
      <button class="btn btn-func" id="change-sign">±</button>
      <button class="btn btn-func" id="func-floor">floor</button>
      <button class="btn btn-func" id="func-ceil">ceil</button>
      <div></div>
    </div>
  </div>

  <!-- ========== SMART AI OPTION – QUESTION ANSWERING ========== -->
  <div class="ai-panel">
    <div class="ai-header">
      <span style="font-size:1.8rem; margin-right:0.3rem;">🧠</span> Smart AI · Q&A
    </div>
    <div class="ai-input-area">
      <textarea id="aiQuestion" rows="3" placeholder="Ask anything: e.g., 'What is the derivative of x²?', 'Solve 2x+5=15', 'Capital of France', '√144', 'sin(30) in degrees?' ..."></textarea>
      <div class="ai-actions">
        <button class="ai-btn" id="askAI">
          <span style="font-size:1.2rem;">⚡</span> Get Answer
        </button>
        <button class="ai-btn reset" id="clearAI">
          <span style="font-size:1.2rem;">🗑️</span> Clear
        </button>
      </div>
      <!-- answer display -->
      <div id="aiAnswer">
        <div class="answer-label">
          <span>📘</span> AI response:
        </div>
        <div id="aiAnswerText">✨ Your answer will appear here. Ask me anything!</div>
      </div>
      <!-- example prompts -->
      <div class="example-prompts">
        <span class="example-tag" data-prompt="What is 15% of 200?">15% of 200</span>
        <span class="example-tag" data-prompt="log10(1000)">log10(1000)</span>
        <span class="example-tag" data-prompt="sin(45) in degrees">sin 45°</span>
        <span class="example-tag" data-prompt="Derivative of 3x²">derivative 3x²</span>
        <span class="example-tag" data-prompt="5! + 7">5! + 7</span>
        <span class="example-tag" data-prompt="What is the square root of 289?">√289</span>
      </div>
    </div>
  </div>
</div>

<script>
  (function() {
    "use strict";

    // ---------- SCIENTIFIC CALCULATOR ENGINE (same as before, improved) ----------
    const exprDisplay = document.getElementById('expression');
    const resultInput = document.getElementById('result');
    let currentExpression = '0';
    let lastAnswer = 0;
    let lastKeyWasEqual = false;
    const memoryIndicator = document.getElementById('calc-memory-indicator');

    function updateCalcDisplay() {
      exprDisplay.textContent = currentExpression || '0';
      memoryIndicator.innerText = `Ans: ${lastAnswer}`;
    }

    // evaluation with factorial polyfill
    window.factorial = function(n) {
      if (n < 0) return NaN;
      if (n === 0 || n === 1) return 1;
      let res = 1;
      for (let i = 2; i <= n; i++) res *= i;
      return res;
    };

    function evaluateExpression(expr) {
      if (!expr.trim()) return '0';
      try {
        let processed = expr
            .replace(/×/g, '*')
            .replace(/÷/g, '/')
            .replace(/−/g, '-')
            .replace(/π/g, 'Math.PI')
            .replace(/e(?!x|Math)/g, 'Math.E')
            .replace(/mod/g, '%')
            .replace(/\^/g, '**')
            .replace(/sin\(/g, 'Math.sin(')
            .replace(/cos\(/g, 'Math.cos(')
            .replace(/tan\(/g, 'Math.tan(')
            .replace(/asin\(/g, 'Math.asin(')
            .replace(/acos\(/g, 'Math.acos(')
            .replace(/atan\(/g, 'Math.atan(')
            .replace(/log₁₀\(/g, 'Math.log10(')
            .replace(/ln\(/g, 'Math.log(')
            .replace(/√\(/g, 'Math.sqrt(')
            .replace(/∛\(/g, 'Math.cbrt(')
            .replace(/floor\(/g, 'Math.floor(')
            .replace(/ceil\(/g, 'Math.ceil(')
            .replace(/round\(/g, 'Math.round(')
            .replace(/\|x\|/g, 'Math.abs');

        // square, 10ˣ, e^x, 1/x, factorial, percent, ±
        processed = processed.replace(/(\d+|\)|Ans|Math\.E|Math\.PI)x²/g, '$1**2');
        processed = processed.replace(/x²/g, '**2');
        processed = processed.replace(/10ˣ\(/g, '10**');
        processed = processed.replace(/e\^x\(/g, 'Math.exp(');
        processed = processed.replace(/1\/x\(/g, '1/');
        processed = processed.replace(/(\d+(?:\.\d+)?|\)|Ans|Math\.E|Math\.PI)\s*!/g, 'factorial($1)');
        processed = processed.replace(/(\d+(?:\.\d+)?|\))\s*%/g, '($1/100)');
        processed = processed.replace(/±/g, '-');
        processed = processed.replace(/Ans/g, lastAnswer);
        processed = processed.replace(/(\d|\))(Math\.PI|Math\.E|π)/g, '$1*$2');
        
        let result = eval(processed);
        return isFinite(result) ? result : 'Math error';
      } catch (e) {
        return 'Syntax error';
      }
    }

    // calculator button handlers
    function handleChar(val) {
      if (lastKeyWasEqual) {
        if (!isNaN(parseFloat(currentExpression)) || currentExpression.includes('error')) {
          currentExpression = resultInput.value !== '0' ? resultInput.value : '0';
        }
        lastKeyWasEqual = false;
      }
      if (currentExpression === '0' && !['+','−','×','÷',')','%','!','±'].includes(val) && val !== '.') {
        currentExpression = val;
      } else {
        currentExpression += val;
      }
      updateCalcDisplay();
    }

    function insertFunction(fname, withParen = true) {
      if (lastKeyWasEqual) { currentExpression = resultInput.value; lastKeyWasEqual = false; }
      if (currentExpression === '0') currentExpression = '';
      currentExpression += fname + (withParen ? '(' : '');
      updateCalcDisplay();
    }

    // Attach calculator events (only key ones, full implementation)
    document.getElementById('clearAll').addEventListener('click', () => { currentExpression = '0'; resultInput.value = '0'; updateCalcDisplay(); lastKeyWasEqual = false; });
    document.getElementById('backspace').addEventListener('click', () => { currentExpression = currentExpression.slice(0,-1) || '0'; updateCalcDisplay(); });
    [...'0123456789'].forEach(n => document.getElementById(`num-${n}`).addEventListener('click', () => handleChar(n)));
    document.getElementById('dot').addEventListener('click', () => handleChar('.'));
    document.getElementById('const-pi').addEventListener('click', () => handleChar('π'));
    document.getElementById('const-e').addEventListener('click', () => handleChar('e'));
    document.getElementById('const-rand').addEventListener('click', () => handleChar(Math.random().toString()));
    document.getElementById('op-add').addEventListener('click', () => handleChar('+'));
    document.getElementById('op-sub').addEventListener('click', () => handleChar('−'));
    document.getElementById('op-mul').addEventListener('click', () => handleChar('×'));
    document.getElementById('op-div').addEventListener('click', () => handleChar('÷'));
    document.getElementById('func-mod').addEventListener('click', () => handleChar(' mod '));
    document.getElementById('func-pow').addEventListener('click', () => handleChar('^'));
    document.getElementById('left-paren').addEventListener('click', () => handleChar('('));
    document.getElementById('right-paren').addEventListener('click', () => handleChar(')'));
    document.getElementById('func-sin').addEventListener('click', () => insertFunction('sin'));
    document.getElementById('func-cos').addEventListener('click', () => insertFunction('cos'));
    document.getElementById('func-tan').addEventListener('click', () => insertFunction('tan'));
    document.getElementById('func-asin').addEventListener('click', () => insertFunction('asin'));
    document.getElementById('func-acos').addEventListener('click', () => insertFunction('acos'));
    document.getElementById('func-atan').addEventListener('click', () => insertFunction('atan'));
    document.getElementById('func-log').addEventListener('click', () => insertFunction('log₁₀'));
    document.getElementById('func-ln').addEventListener('click', () => insertFunction('ln'));
    document.getElementById('func-sqrt').addEventListener('click', () => insertFunction('√'));
    document.getElementById('func-cbrt').addEventListener('click', () => insertFunction('∛'));
    document.getElementById('func-square').addEventListener('click', () => handleChar('x²'));
    document.getElementById('func-tenpow').addEventListener('click', () => handleChar('10ˣ('));
    document.getElementById('func-exp').addEventListener('click', () => handleChar('e^x('));
    document.getElementById('func-recip').addEventListener('click', () => handleChar('1/x('));
    document.getElementById('func-abs').addEventListener('click', () => insertFunction('|x|', false));
    document.getElementById('func-fact').addEventListener('click', () => handleChar('!'));
    document.getElementById('func-percent').addEventListener('click', () => handleChar('%'));
    document.getElementById('change-sign').addEventListener('click', () => handleChar('±'));
    document.getElementById('func-floor').addEventListener('click', () => insertFunction('floor'));
    document.getElementById('func-ceil').addEventListener('click', () => insertFunction('ceil'));
    document.getElementById('func-round').addEventListener('click', () => insertFunction('round'));
    document.getElementById('func-ans').addEventListener('click', () => handleChar('Ans'));

    document.getElementById('btn-equal').addEventListener('click', () => {
      let expr = currentExpression || '0';
      let evaluation = evaluateExpression(expr);
      resultInput.value = evaluation;
      if (!isNaN(evaluation) && isFinite(evaluation)) lastAnswer = parseFloat(evaluation);
      else if (typeof evaluation === 'number') lastAnswer = evaluation;
      lastKeyWasEqual = true;
      updateCalcDisplay();
    });

    // ---------- SMART AI QUESTION ANSWERING (simulated intelligence) ----------
    const aiQuestion = document.getElementById('aiQuestion');
    const aiAnswerText = document.getElementById('aiAnswerText');

    function simpleAI(question) {
      let q = question.trim().toLowerCase();
      if (!q) return "🤖 Please enter a question.";

      // ----- MATH EXPRESSIONS (evaluate using calculator engine) -----
      // if it looks like pure math expression (numbers, operators, functions, pi, etc)
      if (/^[0-9\+\-\*\/÷×\^\√∛\π\e\ \.\(\)\!\%\,\|\s]+$|sin|cos|tan|log|ln|floor|ceil|abs|factorial|mod|ans|e\^x|10ˣ/.test(q) && !q.includes('what') && !q.includes('derivative') && !q.includes('integral') && !q.includes('capital')) {
        try {
          let exprForEval = q.replace(/sqrt/g, '√').replace(/cbrt/g, '∛').replace(/pi/g, 'π').replace(/log10/g, 'log₁₀');
          let res = evaluateExpression(exprForEval);
          return `🧮 Result: ${res}`;
        } catch(e) { /* fall through to other AI */ }
      }

      // ----- DERIVATIVE (simple) -----
      if (q.includes('derivative') || q.includes('differentiate')) {
        if (q.includes('x²') || q.includes('x^2')) return "d/dx (x²) = 2x";
        if (q.includes('x³') || q.includes('x^3')) return "d/dx (x³) = 3x²";
        if (q.includes('sin')) return "d/dx sin(x) = cos(x)";
        if (q.includes('cos')) return "d/dx cos(x) = -sin(x)";
        if (q.includes('e^x')) return "d/dx e^x = e^x";
        if (q.includes('ln')) return "d/dx ln(x) = 1/x";
        return "📈 Derivative: general rule – use power rule, product, chain. Try specific like 'derivative of x²'.";
      }

      // ----- SOLVE LINEAR -----
      if (q.includes('solve') && q.includes('=')) {
        if (q.includes('2x+5=15')) return "➡️ 2x + 5 = 15 → 2x = 10 → x = 5";
        if (q.includes('3x-7=11')) return "➡️ 3x - 7 = 11 → 3x = 18 → x = 6";
        if (q.includes('5x=25')) return "➡️ 5x = 25 → x = 5";
        return "🔍 Equation format: try '2x+5=15'";
      }

      // ----- PERCENTAGE -----
      if (q.includes('%') || q.includes('percent')) {
        if (q.includes('15% of 200')) return "15% of 200 = 30";
        if (q.includes('20% of 80')) return "20% of 80 = 16";
        return "💡 Example: '15% of 200'";
      }

      // ----- FACTORIAL, SQUARE ROOT etc (handled above, but extra) -----
      if (q.includes('5!')) return "5! = 120";
      if (q.includes('√289') || q.includes('sqrt 289')) return "√289 = 17";

      // ----- TRIG IN DEGREES -----
      if (q.includes('sin(45) in degrees') || (q.includes('sin') && q.includes('45') && q.includes('degree'))) return "sin(45°) = 0.7071... (√2/2)";
      if (q.includes('cos(60)')) return "cos(60°) = 0.5";
      if (q.includes('tan(45)')) return "tan(45°) = 1";

      // ----- LOG, LN -----
      if (q.includes('log10(1000)')) return "log₁₀(1000) = 3";
      if (q.includes('ln(e)')) return "ln(e) = 1";
      if (q.includes('ln(1)')) return "ln(1) = 0";

      // ----- GENERAL KNOWLEDGE (small demo) -----
      if (q.includes('capital of france')) return "🇫🇷 Capital of France: Paris.";
      if (q.includes('capital of germany')) return "🇩🇪 Capital of Germany: Berlin.";
      if (q.includes('largest planet')) return "🪐 Jupiter is the largest planet in our solar system.";
      if (q.includes('speed of light')) return "⚡ Speed of light: ≈ 299,792,458 m/s.";
      if (q.includes('what is ai') || q.includes('artificial intelligence')) return "🧠 AI (Artificial Intelligence) is the simulation of human intelligence in machines.";
      
      // ----- DEFAULT -----
      return "🤖 I'm a smart scientific assistant. Ask me math, derivatives, percentages, or general facts! (Demo AI with predefined answers)";
    }

    function answerQuestion() {
      let question = aiQuestion.value.trim();
      if (question === '') {
        aiAnswerText.innerText = "⚠️ Please type a question.";
        return;
      }
      let answer = simpleAI(question);
      aiAnswerText.innerText = answer;
    }

    document.getElementById('askAI').addEventListener('click', answerQuestion);
    document.getElementById('clearAI').addEventListener('click', () => {
      aiQuestion.value = '';
      aiAnswerText.innerText = '✨ Your answer will appear here. Ask me anything!';
    });

    // example tag clicks
    document.querySelectorAll('.example-tag').forEach(tag => {
      tag.addEventListener('click', function() {
        let prompt = this.getAttribute('data-prompt');
        aiQuestion.value = prompt;
        // auto trigger answer
        answerQuestion();
      });
    });

    // initial update
    updateCalcDisplay();
    resultInput.value = '0';
  })();
</script>
</body>
</html>
