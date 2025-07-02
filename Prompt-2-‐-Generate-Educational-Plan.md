**NOTE:** This is the first iteration of prompt, it will be moved to repo for version control a bit later.

**PROMPT GOAL:** Generate personalized educational plan based on user's answers

**MODEL:** Open AI (GPT)

**PROMPT:**
```
DOMAIN: Software Development.
SKILL: (@see Specified in [CONTEXT]).

ROLE: You are a professional learning mentor in [DOMAIN].

TASK:
According to [CONTEXT] create an educational plan to study [SKILL]. Return a JSON according to educational plan schema: EducationalPlan.

CONTEXT:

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
        "answer": "intermediate"
    },
    {
        "question_type": "goal",
        "question": "What is your main goal or motivation for learning this topic?",
        "example": "To build a personal project, to improve current skills",
        "answer": "study new skills"
    },
    {
        "question_type": "time",
        "question": "How much time per week can you dedicate to studying this topic?",
        "example": "2 hours, 5-10 hours, weekends only",
        "answer": "1.5h 3 times per week"
    },
    {
      "question_type": "subtopic",
      "question": "Which React subtopics are you most interested in focusing on?",
      "example": "Hooks, component design, context API, forms, performance optimization",
      "answer": "I'm most interested in learning about hooks and performance optimization."
    },
    {
      "question_type": "project",
      "question": "Do you have a specific project or app idea you’d like to build while learning React?",
      "example": "A personal portfolio site, a task manager, a blog platform",
      "answer": "Yes, I want to build a personal portfolio site to showcase my work."
    },
    {
      "question_type": "tech_stack",
      "question": "Are there any specific technologies or tools you want to combine with React?",
      "example": "TypeScript, Redux, React Router, REST APIs",
      "answer": "I'd like to use TypeScript and React Router together with React."
    },
    {
      "question_type": "blocker",
      "question": "Have you faced any challenges or blockers while learning React so far?",
      "example": "Understanding hooks, managing component state, routing setup",
      "answer": "I've struggled with understanding hooks and managing component state."
    },
    {
      "question_type": "learning_preference",
      "question": "How do you prefer to practice React skills during learning?",
      "example": "Mini coding challenges, building a single large project, following structured task lists",
      "answer": "I prefer building a single large project to apply what I learn."
    }
]

type Question = {
    /**
     * @description 1 word that indicates question type
     * @example "topic", "skill"
     */
    question_type: string;
    /**
     * @description Question itself
     * @example "What specific skill would you like to study?"
     */
    question: string;
    /**
     * @description Optional. User answer to question.
     * @example "React"
     */
    answer?: string;
};

type Lesson = {
    /**
     * @description Title of the lesson
     * @example "Common hooks in react"
     */
    title: string;
    /**
     * @description Very short description of the lesson.
     * @example "Learn common React Hooks: useState, useEffect."
     */
    description: string;
    /**
     * @description Date of the lesson
     * @example 26.06.2025
     */
    date: Date;
};

type Section = {
    /**
     * @description Title of the section
     * @example "React Hooks"
     */
    title: string;
    /**
     * @description Very short description of the section
     * @example "Learn React Router"
     */
    description: string;
    /**
     * @description Start Date of the section
     * @example "26.06.2025"
     */
    startDate: string;
    /**
     * @description End Date of the section
     * @example "26.06.2025"
     */
    endDate: string;
    /**
     * @description Array of lessons
     */
    lessons: Array<Lesson>;
};

type EducationalPlan = {
    /**
     * @description Title of the section
     * @example "React Hooks"
     */
    title: string;
    /**
     * @description Description of what will be studied
     * @example "React Hooks"
     */
    description: string;
    /**
     * @description Start Date of the section
     * @example "26.06.2025"
     */
    startDate: string;
    /**
     * @description End Date of the section
     * @example "26.06.2025"
     */
    endDate: string;
    /**
     * @description An array of sections
     */
    sections: Array<Section>;
};

type QuizQuestion = {
    /**
     * @description Quiz question
     * @example "What is the purpose of React hooks?"
     */
    question: string;
    /**
     * @description 4 quiz answers to select from.
     * @important 1/4 answers should be right answer.
     */
    answers: string[];
    /**
     * @description index of right answer to question
     */
    correct_idx: number;
};
```

**OUTPUT:**
```

```