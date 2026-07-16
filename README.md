# Notes App

**RU:**  
Notes App — это портфолио-проект, демонстрирующий навыки разработки раздельного frontend/backend-приложения на Django REST Framework и Vue.

**EN:**  
Notes App is a portfolio project that demonstrates skills in building a separated frontend/backend application with Django REST Framework and Vue.

---

## О проекте / About the Project

**RU:**  
Notes App — это SPA-приложение для создания, просмотра, редактирования и удаления заметок.  
Проект построен на раздельной архитектуре: backend отвечает за хранение данных и REST API, а frontend отвечает за пользовательский интерфейс и взаимодействие с API.

**EN:**  
Notes App is a SPA application for creating, viewing, editing, and deleting notes.  
The project uses a separated architecture: the backend is responsible for data storage and REST API, while the frontend handles the user interface and API interaction.

---

## Функционал / Features

**RU:**

- Просмотр списка заметок
- Просмотр детальной страницы заметки
- Создание новой заметки
- Редактирование существующей заметки
- Удаление заметки
- Адаптивный интерфейс
- Раздельная frontend/backend-архитектура
- Взаимодействие frontend с backend через REST API

**EN:**

- View a list of notes
- View note details
- Create a new note
- Edit an existing note
- Delete a note
- Responsive user interface
- Separated frontend/backend architecture
- Frontend and backend communication through REST API

---

## Стек / Tech Stack

### Backend

**RU:**

- Python
- Django
- Django REST Framework
- PostgreSQL
- django-cors-headers
- python-decouple


**EN:**

- Python
- Django
- Django REST Framework
- PostgreSQL
- django-cors-headers
- python-decouple

### Frontend

**RU:**

- Vue 3
- Vue Router
- Pinia
- Vite
- Tailwind CSS
- JavaScript
- Fetch API

**EN:**

- Vue 3
- Vue Router
- Pinia
- Vite
- Tailwind CSS
- JavaScript
- Fetch API

---

## Установка / Installation

### RU

Перед запуском убедитесь, что у вас установлены:

- Python 3.12+
- Node.js
- npm
- Git

Клонируйте репозиторий:

```bash
git clone https://github.com/tema-vice/NotesDrfVue.git
cd NotesDrfVue
```

---

### Backend

Перейдите в папку backend:

```bash
cd backend
```

Создайте виртуальное окружение:

```bash
python -m venv .venv
```

Активировать:

```bash
.venv\Scripts\activate
```
Установить зависимости:
```bash
pip install -r requirements.txt
```

Создайте файл `.env` на основе `.env.example`:

```bash
copy .env.example .env
```

Выполните миграции:

```bash
python manage.py migrate
```

Запустите backend-сервер:

```bash
python manage.py runserver
```

Backend будет доступен по адресу:

```text
http://localhost:8000/
```

API заметок:

```text
http://localhost:8000/api/v1/notes/
```

---

### Frontend

Откройте новый терминал и перейдите в папку frontend:

```bash
cd frontend
```

Установите зависимости:

```bash
npm install
```

Запустите frontend-сервер:

```bash
npm run dev
```

Frontend будет доступен по адресу:

```text
http://localhost:5173/
```

---

### EN

Before running the project, make sure you have installed:

- Python 3.12+
- Node.js
- npm
- Git

Clone the repository:

```bash
git clone https://github.com/tema-vice/NotesDrfVue.git
cd NotesDrfVue
```

---

### Backend

Go to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment.

For Windows CMD:

```bash
.venv\Scripts\activate.bat
```

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file based on `.env.example`:

```bash
copy .env.example .env
```

Apply migrations:

```bash
python manage.py migrate
```

Run the backend server:

```bash
python manage.py runserver
```

The backend will be available at:

```text
http://localhost:8000/
```

Notes API:

```text
http://localhost:8000/api/v1/notes/
```

---

### Frontend

Open a new terminal and go to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Run the frontend development server:

```bash
npm run dev
```

The frontend will be available at:

```text
http://localhost:5173/
```

