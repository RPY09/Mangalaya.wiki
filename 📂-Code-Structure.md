🔹 Main Files:

Manga-Laya/
│-- ELIBRARY.html (Landing page)
│-- user.html (User page to browse and buy manga)
│-- libraryadd.html (Librarian page to add new manga)
│-- hogwarts.html (Admin panel for managing books)
│-- books.js (Manages book operations and storage)
│-- user.js (Handles user interactions like search and cart management)
│-- library.css (Main styling file)
│-- README.md (Documentation file)

🔹 Main Classes:

Book Class

class Book {
  constructor(title, author, year, price, image) {
    this.title = title;
    this.author = author;
    this.year = year;
    this.price = price;
    this.image = image;
  }
}

Library Class

class Library {
  constructor() {
    this.books = JSON.parse(localStorage.getItem("books")) || [];
  }
  saveToLocalStorage() {
    localStorage.setItem("books", JSON.stringify(this.books));
  }
}

