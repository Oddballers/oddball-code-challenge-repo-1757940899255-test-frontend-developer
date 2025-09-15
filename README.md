# oddball-code-challenge-repo-1757940899255-test-frontend-developer

# Coding Challenge

## Problem Description
Hi Alex! This challenge is designed for the Frontend Developer position you are applying for. You'll be working with React and TypeScript to build a simple web application. 

## Requirements
- Create a simple task management application where users can add, view, and delete tasks.
- Implement a form to add new tasks and display the list of tasks below.
- Each task should have a delete button to remove it from the list.
- Write unit tests for the main components using Jest.
- Ensure the application is styled using modern CSS practices.

## Technical Specifications  
- Use React with TypeScript.
- The application should be responsive.
- Ensure to follow best practices for code organization and clean coding.
- Use functional components and hooks.

## Starter Files

### File 1: `App.tsx`
```typescript
import React, { useState } from 'react';
import './App.css';
import TaskList from './TaskList';

const App: React.FC = () => {
  const [tasks, setTasks] = useState<string[]>([]);
  const [taskInput, setTaskInput] = useState('');

  const addTask = () => {
    if (taskInput.trim() !== '') {
      setTasks([...tasks, taskInput]);
      setTaskInput('');
    }
  };

  const deleteTask = (taskToDelete: string) => {
    setTasks(tasks.filter(task => task !== taskToDelete));
  };

  return (
    <div className="App">
      <h1>Task Manager</h1>
      <input 
        type="text" 
        value={taskInput} 
        onChange={(e) => setTaskInput(e.target.value)} 
        placeholder="Add a new task" 
      />
      <button onClick={addTask}>Add Task</button>
      <TaskList tasks={tasks} deleteTask={deleteTask} />
    </div>
  );
};

export default App;
```

### File 2: `TaskList.tsx`  
```typescript
import React from 'react';

interface TaskListProps {
  tasks: string[];
  deleteTask: (task: string) => void;
}

const TaskList: React.FC<TaskListProps> = ({ tasks, deleteTask }) => {
  return (
    <ul>
      {tasks.map((task, index) => (
        <li key={index}>
          {task}
          <button onClick={() => deleteTask(task)}>Delete</button>
        </li>
      ))}
    </ul>
  );
};

export default TaskList;
```

### File 3: `App.test.tsx`
```typescript
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import App from './App';

test('renders Task Manager', () => {
  render(<App />);
  const linkElement = screen.getByText(/Task Manager/i);
  expect(linkElement).toBeInTheDocument();
});

test('adds a new task', () => {
  render(<App />);
  const input = screen.getByPlaceholderText(/Add a new task/i);
  const button = screen.getByText(/Add Task/i);
  
  fireEvent.change(input, { target: { value: 'Test Task' } });
  fireEvent.click(button);

  expect(screen.getByText('Test Task')).toBeInTheDocument();
});
```

## Sample Data (if applicable)
No specific sample data is needed for this challenge, as users will input their own tasks.

## Evaluation Criteria
- Correctness: The application should function as described.
- Code Quality: Clarity, structure, and best practices should be followed.
- Testing: Adequacy of unit tests and coverage of core functionality.
- Styling: Visual appeal and responsiveness of the application.

## Submission Instructions
Please submit your code as a zipped file containing all the relevant files, including the starter files provided. Ensure it is structured correctly for easy review.