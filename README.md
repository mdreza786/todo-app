# todo-app
This application is a Daily Task Manager, designed to help users efficiently organize, track, and manage their daily responsibilities. It is a dynamic, single-page web application built using HTML, Tailwind CSS, and pure JavaScript with Local Storage for data persistence.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Advanced Daily To-Do App</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        /* Custom Tailwind Configuration */
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        'primary': '#3b82f6', /* Blue-500 */
                        'secondary': '#1f2937', /* Gray-800 */
                        'success': '#10b981', /* Emerald-500 */
                        'danger': '#ef4444', /* Red-500 */
                    }
                }
            }
        }

        /* Custom scrollbar for task lists */
        .task-list-container::-webkit-scrollbar {
            width: 8px;
        }
        .task-list-container::-webkit-scrollbar-thumb {
            background-color: #4b5563; /* Gray-600 */
            border-radius: 10px;
        }
    </style>
</head>
<body class="bg-gray-100 min-h-screen font-sans">

    <div class="container mx-auto p-4 md:p-8">
        <header class="text-center mb-10">
            <h1 class="text-4xl font-extrabold text-secondary mb-2">Daily Task Manager 📝</h1>
            <p class="text-gray-600">Organize, complete, and track your daily tasks.</p>
        </header>

        <section class="mb-10 bg-white p-6 rounded-xl shadow-lg max-w-2xl mx-auto">
            <form id="task-form" class="flex flex-col sm:flex-row space-y-4 sm:space-y-0 sm:space-x-4">
                <input type="text" id="task-input" placeholder="What task do you need to complete today?"
                       class="flex-grow p-3 border border-gray-300 rounded-lg focus:ring-primary focus:border-primary transition duration-150"
                       required>
                <button type="submit"
                        class="bg-primary text-white py-3 px-6 rounded-lg font-semibold hover:bg-blue-600 transition duration-150 shadow-md">
                    Add Task
                </button>
            </form>
        </section>

        <section class="grid grid-cols-1 lg:grid-cols-2 gap-8 max-w-4xl mx-auto">
            
            <div class="bg-white p-6 rounded-xl shadow-lg border-t-4 border-primary/70">
                <h2 class="text-2xl font-bold text-secondary mb-4 flex items-center justify-between">
                    <span>Pending Tasks</span>
                    <span id="pending-count" class="text-sm bg-primary/20 text-primary px-3 py-1 rounded-full font-bold">0</span>
                </h2>
                <div id="pending-tasks-list" class="task-list-container space-y-3 overflow-y-auto max-h-[50vh]">
                    </div>
                <p id="pending-empty" class="text-center text-gray-500 italic mt-4 hidden">All tasks completed! Add a new one.</p>
            </div>

            <div class="bg-white p-6 rounded-xl shadow-lg border-t-4 border-success/70">
                <h2 class="text-2xl font-bold text-secondary mb-4 flex items-center justify-between">
                    <span>Completed Tasks</span>
                    <span id="completed-count" class="text-sm bg-success/20 text-success px-3 py-1 rounded-full font-bold">0</span>
                </h2>
                <div id="completed-tasks-list" class="task-list-container space-y-3 overflow-y-auto max-h-[50vh]">
                    </div>
                <p id="completed-empty" class="text-center text-gray-500 italic mt-4 hidden">No tasks completed yet.</p>
            </div>
        </section>
    </div>

    <script>
        const taskForm = document.getElementById('task-form');
        const taskInput = document.getElementById('task-input');
        const pendingList = document.getElementById('pending-tasks-list');
        const completedList = document.getElementById('completed-tasks-list');
        const pendingCount = document.getElementById('pending-count');
        const completedCount = document.getElementById('completed-count');

        let tasks = JSON.parse(localStorage.getItem('tasks')) || [];
        
        // --- 1. CORE LOGIC FUNCTIONS ---

        /** Renders all tasks into their respective lists. */
        function renderTasks() {
            pendingList.innerHTML = '';
            completedList.innerHTML = '';
            let pending = 0;
            let completed = 0;

            // Sort by creation date (newest first)
            tasks.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));

            tasks.forEach(task => {
                const taskElement = createTaskElement(task);
                if (task.completed) {
                    completedList.appendChild(taskElement);
                    completed++;
                } else {
                    pendingList.appendChild(taskElement);
                    pending++;
                }
            });

            // Update Counts and Empty Messages
            pendingCount.textContent = pending;
            completedCount.textContent = completed;
            document.getElementById('pending-empty').classList.toggle('hidden', pending > 0);
            document.getElementById('completed-empty').classList.toggle('hidden', completed > 0);
            
            // Save state to local storage
            localStorage.setItem('tasks', JSON.stringify(tasks));
        }

        /** Creates the HTML element for a single task item. */
        function createTaskElement(task) {
            const li = document.createElement('li');
            li.className = `p-4 flex items-center justify-between rounded-lg shadow-sm transition duration-150 ${task.completed ? 'bg-success/10 border-l-4 border-success' : 'bg-gray-50 hover:bg-gray-100 border-l-4 border-primary'}`;
            
            // Task Content
            const contentDiv = document.createElement('div');
            contentDiv.className = 'flex flex-col flex-grow mr-4';
            
            const textSpan = document.createElement('span');
            textSpan.textContent = task.text;
            textSpan.className = `text-gray-900 font-medium ${task.completed ? 'line-through text-success' : ''}`;

            // Date and Time Info
            const dateSpan = document.createElement('span');
            const date = task.completed ? task.completedAt : task.createdAt;
            const label = task.completed ? 'Completed:' : 'Added:';
            dateSpan.textContent = `${label} ${new Date(date).toLocaleString()}`;
            dateSpan.className = 'text-xs text-gray-500 mt-1';
            
            contentDiv.appendChild(textSpan);
            contentDiv.appendChild(dateSpan);
            li.appendChild(contentDiv);

            // Action Buttons
            const actionsDiv = document.createElement('div');
            actionsDiv.className = 'flex space-x-2';

            // Mark Complete/Pending Button
            if (!task.completed) {
                const completeBtn = createButton('Complete', 'bg-success hover:bg-green-600', () => toggleComplete(task.id));
                actionsDiv.appendChild(completeBtn);
            } else {
                const pendingBtn = createButton('Pending', 'bg-primary hover:bg-blue-600', () => toggleComplete(task.id));
                actionsDiv.appendChild(pendingBtn);
            }

            // Edit Button
            const editBtn = createButton('Edit', 'bg-gray-400 hover:bg-gray-500', () => editTask(task.id));
            actionsDiv.appendChild(editBtn);

            // Delete Button
            const deleteBtn = createButton('Delete', 'bg-danger hover:bg-red-600', () => deleteTask(task.id));
            actionsDiv.appendChild(deleteBtn);
            
            li.appendChild(actionsDiv);
            return li;
        }

        /** Helper function to create action buttons. */
        function createButton(text, baseClasses, onClick) {
            const button = document.createElement('button');
            button.textContent = text;
            button.className = `text-white text-xs font-semibold py-2 px-3 rounded-md transition duration-150 ${baseClasses}`;
            button.onclick = onClick;
            return button;
        }

        // --- 2. EVENT HANDLERS ---

        /** Adds a new task to the list. */
        taskForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const text = taskInput.value.trim();
            if (text === '') return;

            const newTask = {
                id: Date.now(), // Unique ID using timestamp
                text,
                completed: false,
                createdAt: new Date().toISOString(),
                completedAt: null
            };

            tasks.push(newTask);
            taskInput.value = '';
            renderTasks();
        });

        /** Toggles the 'completed' status of a task. */
        function toggleComplete(id) {
            const taskIndex = tasks.findIndex(task => task.id === id);
            if (taskIndex > -1) {
                const task = tasks[taskIndex];
                task.completed = !task.completed;
                task.completedAt = task.completed ? new Date().toISOString() : null;
                renderTasks();
            }
        }

        /** Deletes a task from the list. */
        function deleteTask(id) {
            if (confirm('Are you sure you want to delete this task?')) {
                tasks = tasks.filter(task => task.id !== id);
                renderTasks();
            }
        }

        /** Edits the text of a task. */
        function editTask(id) {
            const taskIndex = tasks.findIndex(task => task.id === id);
            if (taskIndex > -1) {
                const task = tasks[taskIndex];
                const newText = prompt('Edit your task:', task.text);

                if (newText !== null && newText.trim() !== '' && newText.trim() !== task.text) {
                    task.text = newText.trim();
                    // Optionally update the edited date/time
                    // task.editedAt = new Date().toISOString(); 
                    renderTasks();
                }
            }
        }

        // --- 3. INITIALIZATION ---

        // Load and render tasks when the page loads
        document.addEventListener('DOMContentLoaded', renderTasks);
    </script>
</body>
</html>   





...................................
body {
  font-family: "Poppins", sans-serif;
  margin: 0;
  padding: 0;
  background-color: #f8f9fa;
  color: #333;
}

header {
  background-color: #007bff;
  color: white;
  text-align: center;
  padding: 2rem 1rem;
}

.profile-img {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  margin-bottom: 1rem;
}

nav a {
  color: white;
  text-decoration: none;
  margin: 0 10px;
  font-weight: bold;
}

nav a:hover {
  text-decoration: underline;
}

.section {
  padding: 2rem;
  text-align: center;
}

.project-container {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 1.5rem;
}

.project {
  background-color: white;
  padding: 1rem;
  border-radius: 10px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
  width: 280px;
}

footer {
  background-color: #222;
  color: white;
  text-align: center;
  padding: 1rem;
}









