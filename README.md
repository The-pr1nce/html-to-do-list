# html-to-do-list
A minimal to-do list that runs entirely in the browser. It is a single HTML file with no build step, no framework and no server.
Features
Asks for your name on first visit and greets you with it (can be changed any time)
Create multiple lists, shown as tabs, and delete a list with its tasks
Add, edit, complete and delete tasks
Progress counter for each list (for example 2 / 5 done)
Everything is saved in the browser's localStorage, so your lists are still there after a refresh
Accessible labels on inputs and buttons, and a clean black-and-white design using the Inter font
Running

Open to_do_list_web_app_assig.html in any modern browser. That's it.

To host it, drop the file into any static host such as GitHub Pages.

How data is stored
Key	Contents
todo_name	The user's name
todo_categories	JSON array of lists
todo_tasks_<listId>	JSON array of tasks for one list

Data stays on the device and browser you used. Clearing site data removes it.

Files
File	Description
to_do_list_web_app_assig.html	The whole app (markup, styles and script)
Tech

HTML, CSS and vanilla JavaScript. The only external resource is the Inter font from Google Fonts, which falls back to the system sans-serif font when offline.
