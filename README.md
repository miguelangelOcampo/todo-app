# TODO-APP

Aplicación de gestión de tareas (Todos) construida con **React**, gestionando navegación con **react-router-dom**, manejo de estados, formularios controlados y consumo de API mediante **json-server**.

---

##  Requisitos

* Node.js instalado
* npm o yarn
* json-server (si no lo tienes, instalar con `npm install -g json-server`)

---

##  Estructura del Proyecto

```
TODO-APP/
│
├── node_modules/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Home.jsx
│   │   ├── TodoList.jsx
│   │   ├── AddTodo.jsx
│   │   
│   │
│   ├── App.css
│   ├── App.js
│   ├── index.css
│   ├── index.js
│   ├── reportWebVitals.js
│   └── setupTests.js
│
└── db.json
```

##  Cómo ejecutar el proyecto

La aplicación usa **dos terminales**: una para React y otra para la API.

###  1. Iniciar la API (json-server)

En la raíz del proyecto asegúrate de tener `db.json`. Luego ejecutar

```bash
json-server --watch db.json --port 3001
```

Esto inicia la API en:

```
http://localhost:3001/todos
```

---

###  2. Iniciar la aplicación React

En una segunda terminal:

```bash
npm start
```

Esto abre la app en:

```
http://localhost:3000/
```

---

##  Rutas principales

* `/` → Página de Inicio
* `/todos` → Listado de todos
* `/add` → Formulario para agregar un nuevo todo


##  Historial de commits

### Commits del 4 de diciembre de 2025

* `refactor: separación de lógica en componentes y limpieza con css`
* `feat: formulario para crear nuevos todos con validación básica e implementación con API`
* `feat: componente Todos.jsx con fetch inicial usando useEffect`
* `feat: creación de estructura inicial con rutas /, /todos y /registro`

---

## 📌 Notas finales

Este proyecto es parte de la actividad **GA1-220501096-03-AA1-EV10 – Navegación, formularios y consumo de datos en React**.

