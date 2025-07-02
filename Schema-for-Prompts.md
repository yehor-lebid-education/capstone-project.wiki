```
SCHEMA:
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