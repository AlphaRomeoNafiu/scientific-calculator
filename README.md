<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>sciCAL · scientific calculator</title>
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
      background: linear-gradient(145deg, #10131e 0%, #1e1f2b 100%);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 1.5rem;
    }
    .calculator {
      max-width: 760px;
      width: 100%;
      background: rgba(22, 26, 35, 0.85);
      backdrop-filter: blur(12px);
      border-radius: 2.5rem;
      padding: 2rem 1.8rem;
      box-shadow: 0 25px 40px -10px rgba(0,0,0,0.45),
                  inset 0 1px 4px rgba(255,255,255,0.08);
      border: 1px solid rgba(255,255,255,0.06);
    }
    /* DISPLAY — full scientific */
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
    /* function indicator (tiny) */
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
    /* button grid — SCIENTIFIC layout */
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
    /* special color classes */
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
    .btn[style*="span"] {
      grid-column: span 2;
    }
    /* responsive */
    @media (max-width: 550px) {
      .calculator { padding: 1.5rem; }
      .keys { gap: 0.5rem; }
      .btn { padding: 0.7rem 0.1rem; font-size: 0.95rem; }
      #result { font-size: 1.8rem; }
    }
    /* scrollbar subtle */
    #expression::-webkit-scrollbar { height: 3px; }
    #expression::-webkit-scrollbar-thumb { background: #49516b; border-radius: 10px; }
  </style>
</head>
<body>
<div class="calculator">
  <!-- display with expression & result -->
  <div class="display-area">
    <div class="func-hint">
      <span>⚡ scientific mode</span>
      <span>rad</span>
    </div>
    <div id="expression">0</div>
    <input type="text" id="result" readonly value="0" tabindex="-1">
  </div>

  <!-- scientific calculator keypad — 6 columns, full functions -->
  <div class="keys">
    <!-- first row: clear, backspace, constants, parenthesis -->
    <button class="btn btn-clear" id="clearAll">AC</button>
    <button class="btn btn-clear" id="backspace">⌫</button>
    <button class="btn btn-const" id="const-pi">π</button>
    <button class="btn btn-const" id="const-e">e</button>
    <button class="btn btn-func" id="left-paren">(</button>
    <button class="btn btn-func" id="right-paren">)</button>

    <!-- second row: power / roots / log -->
    <button class="btn btn-func" id="func-pow">x^y</button>
    <button class="btn btn-func" id="func-sqrt">√</button>
    <button class="btn btn-func" id="func-cbrt">∛</button>
    <button class="btn btn-func" id="func-log">log₁₀</button>
    <button class="btn btn-func" id="func-ln">ln</button>
    <button class="btn btn-func" id="func-exp">e^x</button>

    <!-- third row: trigonometric (rad) & reciprocal -->
    <button class="btn btn-func" id="func-sin">sin</button>
    <button class="btn btn-func" id="func-cos">cos</button>
    <button class="btn btn-func" id="func-tan">tan</button>
    <button class="btn btn-func" id="func-asin">asin</button>
    <button class="btn btn-func" id="func-acos">acos</button>
    <button class="btn btn-func" id="func-atan">atan</button>

    <!-- fourth row: factorial, percent, constants & operators -->
    <button class="btn btn-func" id="func-fact">x!</button>
    <button class="btn btn-func" id="func-percent">%</button>
    <button class="btn btn-const" id="const-rand">rand</button>
    <button class="btn btn-oper" id="op-div">÷</button>
    <button class="btn btn-oper" id="op-mul">×</button>
    <button class="btn btn-oper" id="op-sub">−</button>

    <!-- fifth row: digits 7-9, plus, and extra sci -->
    <button class="btn" id="num-7">7</button>
    <button class="btn" id="num-8">8</button>
    <button class="btn" id="num-9">9</button>
    <button class="btn btn-func" id="func-abs">|x|</button>
    <button class="btn btn-func" id="func-round">round</button>
    <button class="btn btn-oper" id="op-add">+</button>

    <!-- sixth row: 4 5 6, x², 10^x, ans? we do 'ans' memory -->
    <button class="btn" id="num-4">4</button>
    <button class="btn" id="num-5">5</button>
    <button class="btn" id="num-6">6</button>
    <button class="btn btn-func" id="func-square">x²</button>
    <button class="btn btn-func" id="func-tenpow">10ˣ</button>
    <button class="btn btn-func" id="func-ans">Ans</button>

    <!-- seventh row: 1 2 3, 1/x, modulo, equal (span) -->
    <button class="btn" id="num-1">1</button>
    <button class="btn" id="num-2">2</button>
    <button class="btn" id="num-3">3</button>
    <button class="btn btn-func" id="func-recip">1/x</button>
    <button class="btn btn-func" id="func-mod">mod</button>
    <!-- equal spans two columns -->
    <button class="btn btn-equal" id="btn-equal" style="grid-column: span 2;">=</button>

    <!-- last row: 0 . +/- and extra deg? rad is fixed, we add (-) and sign change -->
    <button class="btn" id="num-0">0</button>
    <button class="btn" id="dot">.</button>
    <button class="btn btn-func" id="change-sign">±</button>
    <button class="btn btn-func" id="func-floor">floor</button>
    <button class="btn btn-func" id="func-ceil">ceil</button>
    <div></div> <!-- empty filler to keep 6-col grid tidy -->
  </div>
</div>

<script>
  (function() {
    "use strict";

    // ----- CORE STATE -----
    const exprDisplay = document.getElementById('expression');
    const resultInput = document.getElementById('result');

    // main expression string (what user sees)
    let currentExpression = '0';
    // last answer memory (Ans)
    let lastAnswer = 0;
    // flag to prevent multiple operators etc.
    let lastKeyWasEqual = false;
    // radian mode is fixed (true)

    // ----- INITIAL UPDATE -----
    function updateDisplay() {
      exprDisplay.textContent = currentExpression || '0';
      // result field shows computed value or last error
    }

    // ----- EVALUATION ENGINE (safe + scientific) -----
    function evaluateExpression(expr) {
      // clean up expression for eval
      if (!expr || expr.trim() === '') return '0';
      try {
        // 1. replace visual operators & constants
        let processed = expr
            .replace(/×/g, '*')
            .replace(/÷/g, '/')
            .replace(/−/g, '-')   // minus sign
            .replace(/π/g, 'Math.PI')
            .replace(/e(?!x|xp|Math)/g, 'Math.E') // e constant, not e^
            .replace(/Math\.E\^x/g, 'Math.exp')   // special case e^x, but we treat separately
            .replace(/mod/g, '%')   // modulo
            .replace(/\^/g, '**');  // power (x^y)

        // handle functions with regex (preserve case)
        processed = processed
            .replace(/sin\(/g, 'Math.sin(')
            .replace(/cos\(/g, 'Math.cos(')
            .replace(/tan\(/g, 'Math.tan(')
            .replace(/asin\(/g, 'Math.asin(')
            .replace(/acos\(/g, 'Math.acos(')
            .replace(/atan\(/g, 'Math.atan(')
            .replace(/log₁₀\(/g, 'Math.log10(')   // our symbol
            .replace(/ln\(/g, 'Math.log(')
            .replace(/√\(/g, 'Math.sqrt(')        // sqrt(
            .replace(/∛\(/g, 'Math.cbrt(')        // cube root
            .replace(/\|x\|/g, 'Math.abs')        // but we replace carefully
            .replace(/floor\(/g, 'Math.floor(')
            .replace(/ceil\(/g, 'Math.ceil(')
            .replace(/round\(/g, 'Math.round(');

        // special: standalone x², 10ˣ, e^x, recip, factorial, percent, abs
        // first, handle x^y already as '**'
        // square: x² → **2 (needs number before)
        processed = processed.replace(/(\d+|\)|Ans|Math\.E|Math\.PI|x²)\s*x²/g, '$1**2'); 
        processed = processed.replace(/x²/g, '**2'); // fallback
        // 10ˣ → 10**x
        processed = processed.replace(/10ˣ\(?/g, '10**'); 
        // e^x → Math.exp(
        processed = processed.replace(/e\^x/g, 'Math.exp');
        // 1/x → 1/(...)
        // but careful: we'll catch function 1/x as (1/(...)) via transformation at parse
        processed = processed.replace(/1\/x\(/g, '1/'); 
        // absolute value: |x| handle with parentheses
        processed = processed.replace(/\|x\|/g, 'Math.abs'); 
        // factorial !  (simple only for integers)
        // we'll replace 5! → fact(5) etc using a small polyfill
        // we'll do pre-processing
        processed = processed.replace(/(\d+(?:\.\d+)?|\)|Ans|Math\.E|Math\.PI)\s*!/g, function(match, p1) {
          return `factorial(${p1})`;
        });

        // percent: convert 20% → 0.2, but better as /100
        processed = processed.replace(/(\d+(?:\.\d+)?|\))\s*%/g, '($1/100)');

        // change sign ± : we replace '±' with '-'
        processed = processed.replace(/±/g, '-');

        // Ans memory
        processed = processed.replace(/Ans/g, lastAnswer);

        // Additional: handle implicit multiplication (e.g., '2π' → '2*Math.PI')
        processed = processed.replace(/(\d|\))(Math\.PI|Math\.E|e\b|π)/g, '$1*$2');
        processed = processed.replace(/(Math\.PI|Math\.E|π|e)(\d|\()/g, '$1*$2'); // edge

        // factorial function definition
        window.factorial = function(n) {
          if (n < 0) return NaN;
          if (n === 0 || n === 1) return 1;
          let res = 1;
          for (let i = 2; i <= n; i++) res *= i;
          return res;
        };

        // Check for empty expression
        if (processed === '') return '0';

        // evaluate
        let result = eval(processed);
        // if result is NaN, undefined, Infinity etc.
        if (!isFinite(result)) return 'Math error';
        return result;
      } catch (e) {
        console.warn('Eval error:', e.message);
        return 'Syntax error';
      }
    }

    // ----- BUTTON HANDLING -----
    function handleChar(val) {
      if (lastKeyWasEqual) {
        // if last press was '=', start fresh with result
        if (!isNaN(parseFloat(currentExpression)) || currentExpression.includes('error')) {
          currentExpression = resultInput.value !== '0' ? resultInput.value : '0';
        }
        lastKeyWasEqual = false;
      }

      // Append value
      if (currentExpression === '0' && !isOperator(val) && val !== '.' && val !== '±' && !val.includes('(')) {
        currentExpression = val;
      } else {
        // avoid duplicate operators? we do minimal, but user can edit
        currentExpression += val;
      }
      updateDisplay();
    }

    function isOperator(str) {
      return ['+', '−', '×', '÷', 'mod', '^', '%'].includes(str);
    }

    // Insert function with parentheses
    function insertFunction(fname, withParen = true) {
      if (lastKeyWasEqual) {
        currentExpression = resultInput.value;
        lastKeyWasEqual = false;
      }
      if (currentExpression === '0' || currentExpression === '') currentExpression = '';
      currentExpression += fname + (withParen ? '(' : '');
      updateDisplay();
    }

    // Clear All
    document.getElementById('clearAll').addEventListener('click', () => {
      currentExpression = '0';
      resultInput.value = '0';
      updateDisplay();
      lastKeyWasEqual = false;
    });

    // Backspace
    document.getElementById('backspace').addEventListener('click', () => {
      if (currentExpression.length > 0) {
        currentExpression = currentExpression.slice(0, -1);
        if (currentExpression === '') currentExpression = '0';
        updateDisplay();
      }
    });

    // Numbers & dot
    ['0','1','2','3','4','5','6','7','8','9'].forEach(num => {
      document.getElementById(`num-${num}`).addEventListener('click', () => handleChar(num));
    });
    document.getElementById('dot').addEventListener('click', () => {
      // prevent multiple dots in segment? simple approach
      handleChar('.');
    });

    // constants
    document.getElementById('const-pi').addEventListener('click', () => handleChar('π'));
    document.getElementById('const-e').addEventListener('click', () => handleChar('e'));
    document.getElementById('const-rand').addEventListener('click', () => {
      let r = Math.random();
      handleChar(r.toString());
    });

    // operators
    document.getElementById('op-add').addEventListener('click', () => handleChar('+'));
    document.getElementById('op-sub').addEventListener('click', () => handleChar('−'));
    document.getElementById('op-mul').addEventListener('click', () => handleChar('×'));
    document.getElementById('op-div').addEventListener('click', () => handleChar('÷'));
    document.getElementById('func-mod').addEventListener('click', () => handleChar(' mod '));
    document.getElementById('func-pow').addEventListener('click', () => handleChar('^'));  // x^y
    
    // parentheses
    document.getElementById('left-paren').addEventListener('click', () => handleChar('('));
    document.getElementById('right-paren').addEventListener('click', () => handleChar(')'));

    // scientific functions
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
    document.getElementById('func-tenpow').addEventListener('click', () => handleChar('10ˣ('));  // 10ˣ(
    document.getElementById('func-exp').addEventListener('click', () => handleChar('e^x('));
    document.getElementById('func-recip').addEventListener('click', () => handleChar('1/x(')); 
    document.getElementById('func-abs').addEventListener('click', () => insertFunction('|x|', false)); 
    document.getElementById('func-fact').addEventListener('click', () => handleChar('!'));
    document.getElementById('func-percent').addEventListener('click', () => handleChar('%'));
    document.getElementById('change-sign').addEventListener('click', () => handleChar('±'));
    document.getElementById('func-floor').addEventListener('click', () => insertFunction('floor'));
    document.getElementById('func-ceil').addEventListener('click', () => insertFunction('ceil'));
    document.getElementById('func-round').addEventListener('click', () => insertFunction('round'));

    // Ans button
    document.getElementById('func-ans').addEventListener('click', () => handleChar('Ans'));

    // EQUAL button (evaluate)
    document.getElementById('btn-equal').addEventListener('click', () => {
      let expr = currentExpression || '0';
      let evaluation = evaluateExpression(expr);
      // set result field
      resultInput.value = evaluation;
      // update lastAnswer if numeric
      if (!isNaN(evaluation) && typeof evaluation === 'number' || !isNaN(parseFloat(evaluation)) && isFinite(evaluation)) {
        lastAnswer = parseFloat(evaluation);
      } else if (typeof evaluation === 'string' && !evaluation.includes('error')) {
        // try conversion
        let num = parseFloat(evaluation);
        if (!isNaN(num)) lastAnswer = num;
      }
      // keep expression as is? usually we keep expression, show result below.
      // typical: expression stays, result shown. after equal, next input should replace? 
      // set flag to replace after =
      lastKeyWasEqual = true;
      // but do not change expression automatically
    });

    // initialize
    updateDisplay();
    resultInput.value = '0';

    // also allow keyboard (extra)
    window.addEventListener('keydown', (e) => {
      // minimal: prevent page scroll etc
      if (e.key >= '0' && e.key <= '9') handleChar(e.key);
      if (e.key === '.') handleChar('.');
      if (e.key === '+') handleChar('+');
      if (e.key === '-') handleChar('−');
      if (e.key === '*') handleChar('×');
      if (e.key === '/') handleChar('÷');
      if (e.key === '(') handleChar('(');
      if (e.key === ')') handleChar(')');
      if (e.key === 'Enter') document.getElementById('btn-equal').click();
      if (e.key === 'Escape') document.getElementById('clearAll').click();
      if (e.key === 'Backspace') document.getElementById('backspace').click();
    });

  })();
</script>
</body>
</html>
