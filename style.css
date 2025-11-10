const input = document.getElementById('todo-input');
const form = document.getElementById('todo-form');
const list = document.getElementById('todo-list');

let tasks = JSON.parse(localStorage.getItem('tasks')) || [];

function saveTasks() {
  localStorage.setItem('tasks', JSON.stringify(tasks));
}

function showTasks() {
  list.innerHTML = '';
  tasks.forEach((task, index) => {
    const li = document.createElement('li');

    const text = document.createElement('span');
    text.textContent = task.text;
    if (task.done) text.classList.add('done');
    text.onclick = () => {
      task.done = !task.done;
      saveTasks();
      showTasks();
    };

    const del = document.createElement('button');
    del.textContent = "X";
    del.className = "del";
    del.onclick = () => {
      tasks.splice(index, 1);
      saveTasks();
      showTasks();
    };

    li.append(text, del);
    list.append(li);
  });
}

form.addEventListener('submit', e => {
  e.preventDefault();
  tasks.push({ text: input.value, done: false });
  input.value = '';
  saveTasks();
  showTasks();
});

showTasks();
