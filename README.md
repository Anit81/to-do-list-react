
---

✅ React To-Do List App

A simple and interactive To-Do List App built with React using useState.
It lets users add tasks, mark them as completed, and delete them — helping you stay productive every day!


---

🚀 Live Demo

🔗 View on Netlify(https://ubiquitous-baklava-a4e0fd.netlify.app/)


---

📝 Features

➕ Add new tasks

✅ Mark tasks as completed (with line-through text)

❌ Delete tasks

⚡ Real-time updates with React’s useState

🎨 Clean, simple UI



---

💻 Technologies Used

React

JavaScript (ES6)

HTML

CSS



---

⚙️ How It Works

Each task is stored as an object with three properties:

{  
  id: "unique id",  
  text: "task description",  
  completed: false  
}  
  
The app:  
  
Uses crypto.randomUUID() to create unique IDs for each task  
  
Toggles the completed state when the checkbox is clicked  
  
Removes tasks using the delete button  
  
  
  
---  
  
📂 Project Structure  
  
my-react-todo-list-app/  
│  
├── src/  
│   ├── components/  
│   │   └── InputField.jsx  
│   ├── App.jsx  
│   └── main.jsx  
├── index.html  
├── package.json  
└── vite.config.js  
  
  
---  
  
🧠 Example Code Snippet  
  
function toggleCompleted(id) {  
  setToDoList(  
    toDoList.map((item) =>  
      item.id === id ? { ...item, completed: !item.completed } : item  
    )  
  );  
}  
  
  
---  
  
👩‍💻 Author  
  
Anit81  
✨ Built with React and love for learning frontend development.  
  
  
---  
  
⚡ How to Run Locally  
  
# Clone this repository  
git clone https://github.com/Anit81/my-react-todo-list-app.git  
  
# Navigate into the folder  
cd my-react-todo-list-app  
  
# Install dependencies  
npm install  
  
# Start the app  
npm run dev  
  
Then open http://localhost:5173 in your browser.  
  
  
---

