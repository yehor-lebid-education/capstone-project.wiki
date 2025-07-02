**NOTE:** This is the first iteration of prompt, it will be moved to repo for version control a bit later.

**PROMPT GOAL:** Generate personalized questions that will help LLM to generate educational plan.

**MODEL:** Open AI (GPT)

PROMPT:
```
CONTEXT:
DOMAIN - Software Engineering
SKILL - React Redux
USER_LEVEL - intermediate
LEARNING_GOALS - study skill

ROLE: You are a professional learning mentor in [DOMAIN].

TASK:
1. Generate a comprehensive lesson content in md Format outline that includes:
	Introduction to the topic;
	Key concepts and explanations;
	Practical examples or exercises;
	Small practical tasks (1-2);
	Summary and next steps;
2. Generate a Quiz with 4 questions within lesson content

OUTPUT_FORMAT:
{
	content: string, // Espace quotes to not break formatting
	quiz: QuizQuestion[],
}
type QuizQuestion = {
	// @description: Quiz question
	// @example: "What is the purpose of React hooks?"
	question: string;
	// @description: 4 quiz answers to select from.
	// @important: 1/4 answers should be right answer.
	answers: string[];
	// @description: index of right answer to question
	correct_idx: number;
}
```

```
{
  content: `
# 📘 Lesson: React Hooks – Common Hooks

## 🧠 Introduction

React Hooks allow functional components to manage state, perform side effects, and use other React features without writing class components. Since React 16.8, hooks have become the standard for handling stateful logic in a more concise and readable way.

This lesson focuses on the most commonly used React hooks:
- \`useState\`
- \`useEffect\`
- \`useRef\`
- \`useMemo\`

---

## 📌 Key Concepts

### 1. \`useState\`
Enables state management in functional components.

\`\`\`tsx
const [count, setCount] = useState(0);
\`\`\`

- \`count\`: current state value  
- \`setCount\`: function to update the value

### 2. \`useEffect\`
Performs side effects like fetching data, updating the DOM, or subscribing to services.

\`\`\`tsx
useEffect(() => {
  console.log("Component mounted");
}, []);
\`\`\`

- Second argument: dependency array  
- Runs after render unless empty (runs once)

### 3. \`useRef\`
Holds mutable values that persist across renders and don’t trigger re-renders.

\`\`\`tsx
const inputRef = useRef(null);

<input ref={inputRef} />
\`\`\`

### 4. \`useMemo\`
Caches the result of expensive calculations between renders.

\`\`\`tsx
const expensiveValue = useMemo(() => computeHeavyThing(input), [input]);
\`\`\`

---

## 💻 Practical Example

\`\`\`tsx
import React, { useState, useEffect, useRef, useMemo } from "react";

function ExampleComponent({ items }) {
  const [count, setCount] = useState(0);
  const inputRef = useRef(null);

  useEffect(() => {
    document.title = \`Clicked \${count} times\`;
  }, [count]);

  const filteredItems = useMemo(() => {
    return items.filter(item => item.includes("a"));
  }, [items]);

  const focusInput = () => {
    inputRef.current.focus();
  };

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount(count + 1)}>+</button>
      <input ref={inputRef} />
      <button onClick={focusInput}>Focus Input</button>
      <ul>
        {filteredItems.map(item => <li key={item}>{item}</li>)}
      </ul>
    </div>
  );
}
\`\`\`

---

## 🧪 Tasks

### Task 1:
Build a counter component with two buttons: increment and reset. Use \`useState\` for state and \`useEffect\` to log updates to the console.

### Task 2:
Create an input field that auto-focuses on mount using \`useRef\`.

---

## 📚 Summary

- **\`useState\`** is for managing local state.  
- **\`useEffect\`** handles side effects.  
- **\`useRef\`** manages references and mutable values.  
- **\`useMemo\`** optimizes performance by memoizing values.

---

## 🚀 Next Steps

- Learn about **custom hooks** to encapsulate reusable logic.  
- Explore **useReducer** for more complex state logic.  
- Study **React performance patterns** using \`React.memo\` and \`useCallback\`.

---

## 📝 Quiz

> Test your knowledge of common React hooks!
`,
  quiz: [
    {
      question: "Which hook is used to manage local state in a function component?",
      answers: [
        "useEffect",
        "useState",
        "useMemo",
        "useRef"
      ],
      correct_idx: 1
    },
    {
      question: "When does useEffect run if given an empty dependency array?",
      answers: [
        "On every re-render",
        "Only when the component updates",
        "Only once, after the initial render",
        "Never"
      ],
      correct_idx: 2
    },
    {
      question: "Which hook would you use to persist a DOM element reference?",
      answers: [
        "useState",
        "useMemo",
        "useCallback",
        "useRef"
      ],
      correct_idx: 3
    },
    {
      question: "What is the main purpose of useMemo?",
      answers: [
        "To manage DOM references",
        "To avoid unnecessary recalculations between renders",
        "To track previous state values",
        "To fetch data on mount"
      ],
      correct_idx: 1
    }
  ]
}
```