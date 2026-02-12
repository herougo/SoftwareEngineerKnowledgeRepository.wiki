## Table of Contents

1) [No MVC](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-12-AI-Todo-App-jQuery-Code#no-mvc)
    - [Comments](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-12-AI-Todo-App-jQuery-Code#no-mvc-comments)
2) [MVC](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-12-AI-Todo-App-jQuery-Code#mvc)
    - [Comments](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-12-AI-Todo-App-jQuery-Code#mvc-comments)


## Content

### No MVC

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>jQuery Todo List</title>
    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>

    <style>
        body {
            font-family: system-ui, sans-serif;
            padding: 2rem;
        }

        .todo-container {
            max-width: 400px;
            margin: auto;
        }

        .todo-input {
            display: flex;
            gap: 0.5rem;
        }

        input[type="text"] {
            flex: 1;
            padding: 0.5rem;
            font-size: 1rem;
        }

        button {
            padding: 0.5rem 1rem;
            font-size: 1rem;
            cursor: pointer;
        }

        ul {
            margin-top: 1rem;
            padding-left: 1.2rem;
        }

        li {
            margin-bottom: 0.25rem;
        }
    </style>
</head>
<body>

<div class="todo-container">
    <h2>Todo List</h2>

    <div class="todo-input">
        <input id="todoText" type="text" placeholder="Enter a task..." />
        <button id="addBtn">Add</button>
    </div>

    <ul id="todoList"></ul>
</div>

<script>
    $(function () {
        const $input = $('#todoText');
        const $list = $('#todoList');
        const $button = $('#addBtn');

        function addTodo() {
            const text = $input.val().trim();

            if (!text) return;

            $('<li/>', { text }).appendTo($list);
            $input.val('').focus();
        }

        $button.on('click', addTodo);

        $input.on('keypress', function (e) {
            if (e.which === 13) {
                addTodo();
            }
        });
    });
</script>

</body>
</html>

```

### No MVC Comments

Pros

- simple

Cons

- doesn't scale well with the size of the code


### MVC

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>jQuery MVC Todo</title>
    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>

    <style>
        body {
            font-family: system-ui, sans-serif;
            padding: 2rem;
        }

        .todo-container {
            max-width: 400px;
            margin: auto;
        }

        .todo-input {
            display: flex;
            gap: 0.5rem;
        }

        input[type="text"] {
            flex: 1;
            padding: 0.5rem;
            font-size: 1rem;
        }

        button {
            padding: 0.5rem 1rem;
            font-size: 1rem;
            cursor: pointer;
        }

        ul {
            margin-top: 1rem;
            padding-left: 1.2rem;
        }

        li {
            margin-bottom: 0.25rem;
        }
    </style>
</head>
<body>

<div class="todo-container">
    <h2>Todo List</h2>

    <div class="todo-input">
        <input id="todoText" type="text" placeholder="Enter a task..." />
        <button id="addBtn">Add</button>
    </div>

    <ul id="todoList"></ul>
</div>

<script>
(function () {

    /* =======================
       Model
       ======================= */

    function TodoModel() {
        let todos = [];

        return {
            getAll() {
                return [...todos];
            },

            add(text) {
                todos.push({
                    id: crypto.randomUUID(),
                    text
                });
            },

            remove(id) {
                todos = todos.filter(t => t.id !== id);
            }
        };
    }


    /* =======================
       View
       ======================= */

    function TodoView() {
        const $input = $('#todoText');
        const $list = $('#todoList');

        return {
            getInput() {
                return $input.val();
            },

            clearInput() {
                $input.val('').focus();
            },

            render(todos) {
                $list.empty();

                todos.forEach(todo => {
                    $('<li/>', {
                        text: todo.text,
                        'data-id': todo.id
                    }).appendTo($list);
                });
            }
        };
    }


    /* =======================
       Controller
       ======================= */

    function TodoController(model, view) {

        function addTodo() {
            const text = view.getInput().trim();
            if (!text) return;

            model.add(text);
            view.clearInput();
            view.render(model.getAll());
        }

        function init() {
            $('#addBtn').on('click', addTodo);

            $('#todoText').on('keypress', function (e) {
                if (e.which === 13) addTodo();
            });

            view.render(model.getAll());
        }

        return { init };
    }


    /* =======================
       App Bootstrap
       ======================= */

    $(function () {
        const model = TodoModel();
        const view = TodoView();
        const controller = TodoController(model, view);

        controller.init();
    });

})();
</script>

</body>
</html>

```

### MVC Comments

Pros

- 

Cons

- code is complex (even for a simple todo example)
- list is re-rendered each time

I see. You can define actions in the controller, which changes the model and view and keeps everything in sync. Can we use composition with these MVC packages to form reusable components?
