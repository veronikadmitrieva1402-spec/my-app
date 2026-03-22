<template>
  <div class="app">
    <div class="header">
      <h1>Моя коллекция книг</h1>
    </div>

    <div class="sort-buttons">
      <button class="btn" @click="sortByName">По названию</button>
      <button class="btn" @click="sortByDate">По дате</button>
    </div>

    <div class="form">
      <input v-model="newBook" type="text" placeholder="Название книги" />
      <textarea v-model="description" rows="2" placeholder="Описание"></textarea>
      <input v-model="photoUrl" type="text" placeholder="Ссылка на фото" />
      <button class="btn add-btn" @click="addBook">
        Добавить книгу
      </button>
    </div>

    <div class="books-grid">
      <div v-for="book in books" :key="book.id" class="book-card">
        <img v-if="book.photoUrl" :src="book.photoUrl" alt="Обложка" />
        <div class="book-info">
          <h3>{{ book.title }}</h3>
          <p>{{ book.description || 'Нет описания' }}</p>
          <button class="btn delete-btn" @click="removeBook(book.id)">
            Удалить
          </button>
        </div>
      </div>
    </div>

    <div v-if="books.length === 0" class="empty-message">
      Коллекция пуста.
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const books = ref([])
const newBook = ref('')
const description = ref('')
const photoUrl = ref('')

const addBook = () => {
  if (newBook.value.trim() === '') {
    alert('Введите название книги')
    return
  }

  books.value.push({
    id: Date.now(),
    title: newBook.value,
    description: description.value,
    photoUrl: photoUrl.value
  })

  newBook.value = ''
  description.value = ''
  photoUrl.value = ''
}

const removeBook = (id) => {
  books.value = books.value.filter(book => book.id !== id)
}

const sortByName = () => {
  books.value = [...books.value].sort((a, b) =>
    a.title.localeCompare(b.title)
  )
}

const sortByDate = () => {
  books.value = [...books.value].sort((a, b) => a.id - b.id)
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background-color: #f5f5f5;
}

.app {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.header {
  text-align: center;
  margin-bottom: 30px;
  color: #333;
}

.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.btn:hover {
  opacity: 0.8;
}

.sort-buttons {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 30px;
}

.sort-buttons .btn {
  background-color: #6c757d;
  color: white;
}

.sort-buttons .btn:hover {
  background-color: #5a6268;
}

.form {
  max-width: 500px;
  margin: 0 auto 30px;
  padding: 20px;
  background-color: white;
  border-radius: 10px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.form input,
.form textarea {
  width: 100%;
  padding: 10px;
  margin-bottom: 15px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 14px;
}

.form textarea {
  resize: vertical;
  font-family: Arial, sans-serif;
}

.add-btn {
  width: 100%;
  background-color: #007bff;
  color: white;
  font-size: 16px;
}

.add-btn:hover {
  background-color: #0056b3;
}

.books-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.book-card {
  background-color: white;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s;
}

.book-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

.book-card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
  background-color: #f8f9fa;
}

.book-info {
  padding: 15px;
}

.book-info h3 {
  margin-bottom: 10px;
  color: #333;
  font-size: 18px;
}

.book-info p {
  color: #666;
  line-height: 1.4;
  margin-bottom: 15px;
}

.delete-btn {
  background-color: #dc3545;
  color: white;
  width: 100%;
}

.delete-btn:hover {
  background-color: #c82333;
}

.empty-message {
  text-align: center;
  color: #999;
  margin-top: 50px;
  font-size: 18px;
}

@media (max-width: 768px) {
  .books-grid {
    grid-template-columns: 1fr;
  }

  .form {
    margin: 0 10px 30px;
  }
}
</style>