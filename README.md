# a3
# Projeto MVC em JavaScript (Node + Express + EJS)

Aqui está o **código fonte** do projeto que implementa os requisitos descritos:

---

## 📦 package.json

```json
{
  "name": "mvc-todo",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "node --watch src/server.js",
    "start": "node src/server.js"
  },
  "dependencies": {
    "ejs": "^3.1.10",
    "express": "^4.19.2",
    "morgan": "^1.10.0",
    "method-override": "^3.0.0"
  }
}
```

---

## 🚀 src/server.js

```js
import app from './app.js';

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`✅ Servidor rodando em http://localhost:${PORT}`);
});
```

---

## ⚙️ src/app.js

```js
import express from 'express';
import path from 'path';
import morgan from 'morgan';
import methodOverride from 'method-override';
import todoRoutes from './routes/todoRoutes.js';
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const app = express();

// Middlewares
app.use(morgan('dev'));
app.use(express.urlencoded({ extended: true }));
app.use(express.json());
app.use(methodOverride('_method'));
app.use(express.static(path.join(__dirname, 'public')));

// View engine
app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'ejs');

// Rotas
app.use('/', todoRoutes);

// 404
app.use((req, res) => {
  res.status(404).render('index', { title: 'Não encontrado', content: '<p>Página não encontrada.</p>' });
});

export default app;
```

---

## 🧭 src/routes/todoRoutes.js

```js
import { Router } from 'express';
import * as TodoController from '../controllers/todoController.js';

const router = Router();

router.get('/', (req, res) => res.redirect('/todos'));
router.get('/todos', TodoController.list);
router.get('/todos/new', TodoController.newForm);
router.post('/todos', TodoController.create);
router.get('/todos/:id/edit', TodoController.editForm);
router.put('/todos/:id', TodoController.update);
router.patch('/todos/:id/toggle', TodoController.toggle);
router.delete('/todos/:id', TodoController.remove);

export default router;
```

---

## 🧠 src/models/Todo.js

```js
let seq = 1;
const store = new Map();

export function all() {
  return Array.from(store.values()).sort((a, b) => a.id - b.id);
}

export function find(id) {
  return store.get(Number(id)) || null;
}

export function create({ titulo, descricao }) {
  if (!titulo || !titulo.trim()) {
    throw new Error('Título é obrigatório');
  }
  const now = new Date();
  const todo = { id: seq++, titulo: titulo.trim(), descricao: (descricao || '').trim(), feito: false, criadoEm: now };
  store.set(todo.id, todo);
  return todo;
}

export function update(id, { titulo, descricao }) {
  const todo = find(id);
  if (!todo) throw new Error('Tarefa não encontrada');
  if (!titulo || !titulo.trim()) throw new Error('Título é obrigatório');
  todo.titulo = titulo.trim();
  todo.descricao = (descricao || '').trim();
  return todo;
}

export function toggle(id) {
  const todo = find(id);
  if (!todo) throw new Error('Tarefa não encontrada');
  todo.feito = !todo.feito;
  return todo;
}

export function remove(id) {
  return store.delete(Number(id));
}
```

---

## 🕹️ src/controllers/todoController.js

```js
import * as Todo from '../models/Todo.js';

export function list(req, res) {
  const todos = Todo.all();
  res.render('index', {
    title: 'Minhas Tarefas',
    content: req.app.render('todos/li
```
