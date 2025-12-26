# Data Model: ROS 2 Robotics Education Module

## Entities

### Chapter
- **Fields**:
  - id: string (unique identifier)
  - title: string (chapter title)
  - content: string (markdown content)
  - order: integer (sequence in the module)
  - objectives: array of strings (learning objectives)
  - exercises: array of exercise objects
  - prerequisites: array of strings (required knowledge)

- **Validation rules**:
  - title must be 1-100 characters
  - order must be positive integer
  - content must be valid markdown

- **State transitions**: N/A (static content)

### Exercise
- **Fields**:
  - id: string (unique identifier)
  - title: string (exercise title)
  - description: string (detailed description)
  - type: string (code, quiz, simulation)
  - difficulty: string (beginner, intermediate, advanced)
  - solution: string (solution or answer)
  - hints: array of strings (helpful hints)

- **Validation rules**:
  - type must be one of: code, quiz, simulation
  - difficulty must be one of: beginner, intermediate, advanced

### LearningPath
- **Fields**:
  - id: string (unique identifier)
  - name: string (name of the path)
  - chapters: array of chapter references
  - estimatedDuration: integer (in minutes)
  - completionCriteria: string (what defines completion)

- **Validation rules**:
  - estimatedDuration must be positive integer
  - chapters must reference valid chapter IDs

### UserProgress
- **Fields**:
  - userId: string (user identifier)
  - chapterId: string (chapter being tracked)
  - status: string (not-started, in-progress, completed)
  - completionPercentage: number (0-100)
  - lastAccessed: date (timestamp of last interaction)
  - exerciseResults: array of exercise result objects

- **Validation rules**:
  - status must be one of: not-started, in-progress, completed
  - completionPercentage must be between 0 and 100

### ExerciseResult
- **Fields**:
  - exerciseId: string (reference to exercise)
  - userAnswer: string (user's answer)
  - isCorrect: boolean (whether answer was correct)
  - timestamp: date (when exercise was completed)

- **Validation rules**:
  - isCorrect must be boolean
  - timestamp must be valid date

## Relationships
- LearningPath contains multiple Chapters
- Chapter contains multiple Exercises
- UserProgress tracks progress for a User on a Chapter
- UserProgress contains multiple ExerciseResults

## Validation Rules from Requirements
- All content must be accessible to users with Python experience but no robotics background
- Content must follow the "robotic nervous system" metaphor throughout
- Each chapter must provide hands-on exercises to reinforce learning
- Content must be organized in structured, accessible format for online learning