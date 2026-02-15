<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>TaskBuddy</title>

<style>
body {
    font-family: Arial, sans-serif;
    background: #f5f5f5;
}

.container {
    width: 500px;
    margin: 40px auto;
}

h1 {
    color: #4CAF50;
}

input {
    padding: 6px;
    width: 70%;
}

button {
    padding: 6px 10px;
    margin-left: 5px;
    cursor: pointer;
}

.task {
    border: 1px solid #ccc;
    padding: 10px;
    margin-top: 10px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.completed {
    text-decoration: line-through;
    color: gray;
}

.actions button {
    margin-left: 5px;
}

.counter {
    margin-top: 20px;
}
</style>
</head>

<body>

<div class="container">

    <h1>TaskBuddy</h1>

    <input type="text" id="taskInput" placeholder="New Task">
    <button onclick="addTask()">Add Task</button>

    <div id="taskList"></div>

    <div class="counter">
        <p>Count: <span id="count">0</span></p>
        <button onclick="increase()">Increase +</button>
    </div>

</div>

<script>

let tasks = [];
let count = 0;

function addTask() {
    let input = document.getElementById("taskInput");
    let text = input.value.trim();

    if (text === "") return;

    tasks.push({
        text: text,
        completed: false
    });

    input.value = "";
    renderTasks();
}

function renderTasks() {
    let list = document.getElementById("taskList");
    list.innerHTML = "";

    tasks.forEach((task, index) => {

        let div = document.createElement("div");
        div.className = "task";

        let span = document.createElement("span");
        span.textContent = task.text;

        if (task.completed) {
            span.classList.add("completed");
        }

        let actions = document.createElement("div");
        actions.className = "actions";

        let completeBtn = document.createElement("button");
        completeBtn.textContent = "Complete";
        completeBtn.onclick = () => {
            task.completed = !task.completed;
            renderTasks();
        };

        let deleteBtn = document.createElement("button");
        deleteBtn.textContent = "Delete";
        deleteBtn.style.color = "red";
        deleteBtn.onclick = () => {
            tasks.splice(index, 1);
            renderTasks();
        };

        actions.appendChild(completeBtn);
        actions.appendChild(deleteBtn);

        div.appendChild(span);
        div.appendChild(actions);

        list.appendChild(div);
    });
}

function increase() {
    count++;
    document.getElementById("count").textContent = count;
}

</script>

</body>
</html>