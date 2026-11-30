<<<<<<< HEAD
# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
=======
# Ex04 Simple Calculator - React Project
## Date:30-11-2026
## Name : YUVASHREE R
## Reg No :212224040378

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
app.jsx
```

import { useState } from "react";
import "./App.css";

function App() {
  const [display, setDisplay] = useState("");
  const [result, setResult] = useState("");

  const handleClick = (value) => {
    if (value === "C") {
      setDisplay("");
      setResult("");
    } else if (value === "DEL") {
      setDisplay(display.slice(0, -1));
      setResult("");
    } else if (value === "=") {
      try {
        if (!display || !/^[0-9+\-*/.() ]+$/.test(display)) {
          setResult("Error");
          return;
        }

        const answer = Function(
          `"use strict"; return (${display})`
        )();

        setResult(
          Number.isFinite(answer) ? String(answer) : "Error"
        );
      } catch {
        setResult("Error");
      }
    } else {
      setDisplay(display + value);
      setResult("");
    }
  };

  const buttons = [
    "C", "DEL", "%", "/",
    "7", "8", "9", "*",
    "4", "5", "6", "-",
    "1", "2", "3", "+",
    "00", "0", ".", "="
  ];

  return (
    <div className="container">
      <div className="calculator">
        <h2>Simple Calculator</h2>

        <div className="display">
          <div className="expression">
            {result !== "" ? `${display} =` : display || "0"}
          </div>

          <div className="answer">
            {result !== "" ? result : ""}
          </div>
        </div>

        <div className="buttons">
          {buttons.map((button) => (
            <button
              key={button}
              onClick={() => handleClick(button)}
              className={
                button === "="
                  ? "equal"
                  : ["+", "-", "*", "/", "%"].includes(button)
                  ? "operator"
                  : button === "C" || button === "DEL"
                  ? "clear"
                  : ""
              }
            >
              {button}
            </button>
          ))}
        </div>
      </div>
    </div>
  );
}

export default App;

```
app.css
```

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: plum;
}

.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.calculator {
  width: 340px;
  padding: 25px;
  background: white;
  border-radius: 15px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

h2 {
  text-align: center;
  margin-bottom: 20px;
  color: #ad1457;
}


.display {
  width: 100%;
  min-height: 100px;
  margin-bottom: 20px;
  padding: 12px;
  border: 2px solid #f8bbd0;
  border-radius: 8px;
  background: #fff5f8;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  text-align: right;
  overflow: hidden;
  word-break: break-all;
}

.expression {
  font-size: 18px;
  color: #777;
}

.answer {
  font-size: 32px;
  font-weight: bold;
  color: #ad1457;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

button {
  height: 55px;
  border: none;
  border-radius: 8px;
  background: burlywood;
  font-size: 20px;
  cursor: pointer;
  transition: 0.2s;
}

button:hover {
  background: black;
}

.operator {
  background: #fce4ec;
  color: #ad1457;
  font-weight: bold;
}

.clear {
  background: #f48fb1;
  color: white;
}

.equal {
  background: #ad1457;
  color: white;
  font-weight: bold;
}

.equal:hover {
  background: #880e4f;
}

```


## OUTPUT
![alt text](<Screenshot 2026-11-30 153622.png>)

## RESULT
The program for developing a simple calculator in React.js is executed successfully.
>>>>>>> 4e19db62aa19caf13d0adf328b175b5de632f187
