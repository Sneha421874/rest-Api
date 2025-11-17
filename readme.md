# 📚 Books REST API (Node.js + Express)

A simple REST API built using **Node.js** and **Express.js** to manage a list of books.
This project demonstrates **CRUD operations**, Express routing, and JSON handling.
Data is stored **in memory** (no database).

---

## 🚀 Features (CRUD)

| Method | Endpoint     | Description             |
| ------ | ------------ | ----------------------- |
| GET    | `/books`     | Get all books           |
| POST   | `/books`     | Add a new book          |
| PUT    | `/books/:id` | Update an existing book |
| DELETE | `/books/:id` | Delete a book           |

---

## 📦 Installation & Setup

### 1️⃣ Clone or download the project

Open terminal in the project folder.

### 2️⃣ Install dependencies

```
npm install
```

### 3️⃣ Run the server

```
node index.js
```

### 4️⃣ Server URL

```
http://localhost:3000
```

---

## 🧪 Testing (Using Postman)

### ➤ GET all books

`GET http://localhost:3000/books`

### ➤ Add a new book

`POST http://localhost:3000/books`
Body (JSON):

```json
{
  "title": "New Book",
  "author": "Author Name"
}
```

### ➤ Update a book

`PUT http://localhost:3000/books/1`
Body:

```json
{
  "title": "Updated Title",
  "author": "Updated Author"
}
```

### ➤ Delete a book

`DELETE http://localhost:3000/books/1`

---

## 🛠 Tech Used

* Node.js
* Express.js
* Postman (for testing)

---

## 📌 Note

This project does **not** use any database — data resets on server restart.


