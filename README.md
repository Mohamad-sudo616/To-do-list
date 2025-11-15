This project is called To-Do or the To-Do List. The main idea of this project is to create a simple web application where the user can add, edit, delete, and complete tasks, and keep track of their progress. The project is made using HTML, CSS, and JavaScript, and it stores the tasks in the browser so that they don’t disappear when you refresh the page.



The first step in the project was creating the HTML file. This file contains the basic structure of the web page, including the head and body. In the head, I put the title of the program and connected the CSS and JavaScript files. In the body, I added the main structure, which includes a form where the user can type a new task, a button to add the task, and a list to display all the tasks. The add button is shown as a plus icon next to the input field, and whenever the user types a task and clicks the button (or presses Enter), the task is added automatically to the list of tasks below. You can add as many tasks as you want, and the program will keep showing them in order.

After building the HTML, I worked on the styling using CSS. I created a separate style.css file and linked it to the HTML. In the CSS, I selected the elements using IDs and class names and applied different styles to make the interface look nice. For example, I centered the main container on the page, added spacing between the elements, changed the colors of texts and backgrounds, and applied some background effects like blurring certain parts. I also added hover effects for buttons so that when the user moves the mouse over them, they change color or style slightly, making the app feel interactive. To make the design more modern, I rounded the borders of the form and buttons so they look smooth and professional, and I also tried to make the interface simple and easy to use.

The JavaScript file is the main part of the program because it adds functionality to the HTML. Without JavaScript, the buttons would not do anything, and the tasks could not be added, edited, or deleted. The JavaScript handles several tasks. First, it allows the user to add a new task. When the user clicks the add button or presses Enter, the code creates a new list item with a checkbox, the task text, and two buttons (edit and delete). Then it appends this list item to the task list below the input.

Second, the program allows the user to edit tasks. If a task is not yet completed, you can click the edit button to put the task text back into the input field, change it, and then re-add it. Completed tasks cannot be edited to avoid confusion.

Third, the JavaScript lets the user  delete tasks. Every task has a delete button, and when you click it, the task is removed from the list immediately.

Fourth, the program allows the user to mark tasks as completed using the checkboxes. When you check a task, it visually changes, the edit button is disabled, and the task is counted as completed in the progress bar. The program keeps track of how many tasks are completed and how many are remaining.

The program also has  aprogress featur. At the top of the list, there is a small circle showing the completed tasks over the total tasks, like 2 / 5. Below that, there is a progress bar that visually fills as you complete more tasks. This gives the user a sense of accomplishment and helps them see their progress easily.

Another important feature is local storag. This means that all the tasks and their completed status are saved in the browser. If you refresh the page or close the browser and come back later, the tasks will still be there. The JavaScript saves the tasks to local storage whenever you add, edit, delete, or complete a task, and it loads the tasks from local storage when the page is loaded.

Finally, the program is built to be simple, interactive, and user-friendly. It combines HTML for structure, CSS for styling, and JavaScript for functionality. It teaches important web development concepts like manipulating the DOM, handling events, and storing data in the browser.

In conclusion, this To-Do List project is a complete little web app that helps users manage their tasks. It has a clean interface, interactive buttons, progress tracking, and persistent storage. Even though it is a simple project, it includes many features that are commonly used in real-world applications, making it a good exercise in web development and a solid final project for the CS50 course.

thanks for reading.