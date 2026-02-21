# 📦 Proyecto React con Bootstrap y Props

## 📄 Descripción
Este proyecto es una aplicación desarrollada con React que utiliza Bootstrap para el diseño responsivo y el sistema de props para la comunicación entre componentes. Su objetivo es mostrar una estructura moderna de frontend, aplicando buenas prácticas en la organización de componentes y reutilización de código.

---

## 🚀 Características principales
- ⚛️ Desarrollo basado en componentes con React.
- 🎨 Diseño responsivo utilizando Bootstrap.
- 🔄 Comunicación entre componentes mediante props.
- 📁 Estructura modular y organizada.
- 📱 Interfaz adaptable a diferentes tamaños de pantalla.
- 🧩 Componentes reutilizables para mayor escalabilidad.

---

## 🖥️ Interfaz gráfica
La interfaz del proyecto está diseñada con Bootstrap, ofreciendo:
- Barra de navegación responsiva.
- Secciones organizadas con contenedores y filas.
- Componentes visuales como cards, botones y formularios.
- Estilo limpio y moderno orientado a la experiencia del usuario.

---

## 🏗️ Arquitectura del Proyecto
El proyecto sigue una arquitectura basada en componentes:
miPrimerApp/
│
├── src/
│ ├── components/
│ │ ├── Header.jsx
│ │ ├── Footer.jsx
│ │ └── Card.jsx
│ │
│ ├── features/
│ │ └── layout/
│ │ └── components/
│ │ └── Footer.jsx
│ │
│ ├── App.jsx
│ └── main.jsx
│
├── public/
├── package.json
└── vite.config.js


### 📌 Flujo de comunicación
- `App.jsx` actúa como componente principal.
- Los datos se envían a los componentes hijos mediante **props**.
- Los componentes renderizan contenido dinámico según las props recibidas.

---

## 👨‍💻 Datos importantes del Autor
- Nombre: Gian Franco Piedra Hita  
- Rol: Desarrollador Frontend en formación  
- Tecnologías usadas: React, Bootstrap, JavaScript, Vite  
- País: Colombia  
- Objetivo del proyecto: Practicar el uso de React con props y estilos responsivos con Bootstrap para fortalecer habilidades en desarrollo frontend.

---

## 📦 Instalación y ejecución
1. Clonar el repositorio:
```bash
git clone https://github.com/TU-USUARIO/miPrimerApp.git
