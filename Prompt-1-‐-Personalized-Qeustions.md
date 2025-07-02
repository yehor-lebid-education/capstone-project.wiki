**NOTE:** This is the first iteration of prompt, it will be moved to repo for version control a bit later.

**PROMPT GOAL:** Generate personalized questions that will help LLM to generate educational plan.

**MODEL:** Open AI (GPT)

**PROMPT:**

```
[TECHNICAL_CONTEXT] - Tech context for prompt: Output types, data structures that should be user, etc.
[ROLE] - AI Agent should act as a provided role.
[DOMAIN] - Global domain (for example: Software Development)
[SKILL] - Specific skill within domain (for example React/Redux)
[TASK] - Provided Task to be executed
[INPUT] - Additional input for more context for tast.


DOMAIN:
Software Engineering.

SKILL:
React

TECHNICAL_CONTEXT:

ROLE:
You are a professional learning mentor in [DOMAIN] skill [SKILL].

INPUT:
[
  { 
    "question_type": "topic", 
    "question": "What specific topic or skill would you like to study or improve?", 
    "example": "Web development, data analysis, project management",
    "answer": "React"
  },
  { 
    "question_type": "level", 
    "question": "How would you describe your current experience or knowledge level in this area?", 
    "example": "Beginner, intermediate, advanced",
    "answer": "intermediate",
  },
  { 
    "question_type": "goal", 
    "question": "What is your main goal or motivation for learning this topic?", 
    "example": "To build a personal project, to improve current skills",
    "answer": "study new skills",
  },
  { 
    "question_type": "time", 
    "question": "How much time per week can you dedicate to studying this topic?", 
    "example": "2 hours, 5-10 hours, weekends only",
    "answer": "1.5h 3 times per weeek",
  }
]

TASK:
According to provided INPUTS from user: generate 5 questions that will help you to generate educational plan for user to learn [SKILL] mentioned in question with question_type "skill".
Return output as JSON: { questions: Question[] }

type Question = {
	// @description: 1 word that indicates question type
	// @example: "topic", "skill"
	question_type: string;
	// @description: Question itself
	// @example: "What specific skill would you like to study?"
	question: string;
	// @description: Optional. User answer to question.
	// @example: "React"
	answer?: string
};
```

**OUTPUT:**
```
EXAMPLE OUTPUT:

{
  "questions": [
    {
      "question_type": "subtopic",
      "question": "Which React subtopics are you most interested in focusing on?",
      "example": "Hooks, component design, context API, forms, performance optimization"
    },
    {
      "question_type": "project",
      "question": "Do you have a specific project or app idea you’d like to build while learning React?",
      "example": "A personal portfolio site, a task manager, a blog platform"
    },
    {
      "question_type": "tech_stack",
      "question": "Are there any specific technologies or tools you want to combine with React?",
      "example": "TypeScript, Redux, React Router, REST APIs"
    },
    {
      "question_type": "blocker",
      "question": "Have you faced any challenges or blockers while learning React so far?",
      "example": "Understanding hooks, managing component state, routing setup"
    },
    {
      "question_type": "learning_preference",
      "question": "How do you prefer to practice React skills during learning?",
      "example": "Mini coding challenges, building a single large project, following structured task lists"
    }
  ]
}
```