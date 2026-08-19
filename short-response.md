# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use exact terms and concepts from the lesson.

Your responses will each be evaluated out of 3 points for writing quality and 3 points for technical accuracy (6 points per question, 30 points total).

---

## Question 1 — REST Principles

The Todo Tracker API is a **RESTful** API. Identify at least **3 specific design decisions** in the API that make it RESTful, and explain what each one communicates to a client developer. Consider the URL structure, HTTP methods, and status codes used.

**Your answer here**:

First, it uses plural nouns for resource paths instead of verbs, like `/api/todos`, which clearly communicates to developers exactly what collection of resources they are interacting with. Second, it uses standard HTTP methods to represent CRUD actions, where a `GET` request explicitly means fetching data and a `DELETE` request explicitly means removing a resource. Third, it returns semantic HTTP status codes, like a `201 Created` for a successful post or a `404 Not Found` for a missing item, instantly telling the client code the exact result of their operation.

---

## Question 2 — Separation of Concerns

What problem is caused by mixing data logic and request/response logic in a single file? What does separating them into a model and controller enable? Be specific about what gets harder and what gets easier.

**Your answer here**:

Mixing your data manipulation directly with your HTTP request-response handling makes your codebase incredibly bloated, brittle, and difficult to test or maintain as it grows. separating them into a model and a controller creates a clean architecture where the model only cares about managing raw data arrays or databases, and the controller only cares about parsing HTTP requests and sending back responses. While it makes the initial setup slightly harder because you have to manage multiple files and imports, it makes debugging, scaling, and writing automated tests way easier since each file has exactly one clear job.

## Question 3 — Request Lifecycle

Walk through what happens, step by step, when the user clicks a checkbox to toggle a todo's `isDone` field. Name each file and function in your MVC structure that gets involved, in the order it runs, and describe what it does.

**Your answer here**:

First, the client-side event triggers a `fetch()` request with a `PATCH` method targeting a specific item endpoint. Next, the server matches this route in your main app router file and routes the request over to the `updateTodo` function inside your controller file. The controller extracts the ID from `req.params`, validates any incoming data, and then calls a model method like `Todo.toggleComplete(id)` located in your model file to actually mutate the data layer. Finally, once the model updates the state and returns the new object, control passes back to the controller function which sends a `200 OK` status and the updated todo JSON back to the client application to refresh the UI.

---

## Question 4 — Code Sorting

Below is a `createTodo` function that does everything in one place. For each numbered line, identify whether it belongs in the **model** or the **controller**, and explain why.

```js
const createTodo = (req, res) => {
  /* 1 */ const { task } = req.body;
  /* 2 */ if (!task)
    return res.status(400).send({ message: "task is required" });
  /* 3 */ const newTodo = { id: getId(), task, isDone: false };
  /* 4 */ todos.push(newTodo);
  /* 5 */ res.status(201).send(newTodo);
};
```

**Your answer here**:

Lines 1 and 2 belong in the **controller** because they deal directly with parsing the incoming HTTP request body and handling immediate request validation and error signaling. Lines 3 and 4 belong in the **model** because they handle business and data logic, specifically constructing the actual data schema object and mutating the underlying `todos` data store array. Line 5 belongs back in the **controller** because its sole responsibility is formulating the final HTTP response status code and broadcasting the JSON payload back to the client.
