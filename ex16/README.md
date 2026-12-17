# ex16 — To-do List Application

## Description

An interactive To-do List web application rendered as a centered `600px` card. The exercise practises managing a task state array in JavaScript, DOM rendering with `DocumentFragment`, adding/deleting items, toggling completion (`done`), and automatically counting remaining tasks.

- `<article class="todo-app">` wraps `<header class="todo-header">` (`#6d28d9` background), `<form class="todo-form">`, `<ul class="todo-list" id="todo-list">`, and `<footer class="todo-footer" id="todo-counter">`.
- `#todo-form` pairs `<input id="todo-input">` (`flex: 1`) with `.btn-add` (`"Thêm"`), supporting both button click and Enter submission while validating non-empty input via `#todo-error`.
- Each `<li class="todo-item">` contains a `.todo-toggle` button (`.todo-check` square + `.todo-text`) and a `.btn-delete` (`"Xoá"`, `#fde2e2` background, `#b91c1c` text) button; completed items get `.done` (purple `#6d28d9` check box, `#9ca3af` `line-through` text).
- `js/script.js` maintains the `tasks` array and runs `renderTasks()` + `updateCounter()` to keep `"Còn X việc chưa hoàn thành"` updated on every add, toggle, or delete.
- Colours are declared once in `:root`: `--primary-purple`, `--check-border`, `--border-dashed`, `--text-done`, `--delete-bg`, `--delete-text`, `--bg-page`, `--bg-card`, `--text-main`, `--border-input`.

## Installation & Run

```bash
git clone https://github.com/vudan150907-beep/cse122-2551260998.git
cd cse122-2551260998/ex16
```

Open `index.html` in Chrome or Edge. No dependency, no build step, works offline.

## Usage

1. Load the page — the initial 3 sample tasks render with `"Còn 2 việc chưa hoàn thành"` in the footer.
2. Type a new task in `#todo-input` and press Enter or click **Thêm** to append it to the list.
3. Click any task row to toggle its completed state (`.done`), or click **Xoá** to remove it and watch the counter update automatically.

## Screenshot

![ex16 result](images/ex16-ket-qua.png)

*Figure: ex16 rendered in Chrome at a desktop window width.*

## Author & Contact

- **Name:** Vũ Thế Đan
- **Student ID:** 2551260998
- **Course:** CSE122 — Fundamental Web Application Development
- **GitHub:** https://github.com/vudan150907-beep/cse122-2551260998.git
