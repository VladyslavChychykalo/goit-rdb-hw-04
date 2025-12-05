CREATE SCHEMA LibraryManagement;

USE LibraryManagement;

CREATE TABLE authors (
    author_id INT AUTO_INCREMENT PRIMARY KEY,
    author_name VARCHAR(255)
);

INSERT INTO authors (author_name)
VALUES ('Steven King'), ('Harper Li');

SELECT * FROM authors;

CREATE TABLE genres (
	genre_id INT AUTO_INCREMENT PRIMARY KEY,
    genre_name VARCHAR(255)
);

INSERT INTO genres (genre_name)
VALUES ('Thriller'), ('Horror');

SELECT * FROM genres;

CREATE TABLE books (
	book_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255),
    publication_year DATE,
    author_id INT,
    genre_id INT,
    FOREIGN KEY (author_id) REFERENCES authors(author_id),
    FOREIGN KEY (author_id) REFERENCES genres(genre_id)
);

INSERT INTO books (title, publication_year, author_id, genre_id)
VALUES ('It', '1960-07-11', 1, 2), ('To kill a mockingbird', '1986-09-15', 2, 1);

SELECT * FROM books;
SELECT
    b.book_id,
    b.title,
    b.publication_year,
    a.author_name AS author,
    g.genre_name AS genre
FROM books AS b
JOIN authors AS a ON b.author_id = a.author_id
JOIN genres AS g ON b.genre_id  = g.genre_id;

CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255),
    email VARCHAR(255)
);

INSERT INTO users (username, email)
VALUES ('Sam', 'sam@test.com'), ('Victor', 'victor@test.com');

SELECT * FROM users;

CREATE TABLE borrowed_books (
    borrow_id INT AUTO_INCREMENT PRIMARY KEY,
    borrow_date DATE,
    return_date DATE,
	book_id INT,
    user_id INT,
    FOREIGN KEY (book_id) REFERENCES books(book_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

INSERT INTO borrowed_books (borrow_date, return_date, book_id, user_id)
VALUES ('1984-01-01', '2077-01-01', 1, 2), ('1991-01-01', '2078-01-01', 2, 1);

SELECT * FROM borrowed_books;
SELECT
    bb.borrow_id,
    bb.borrow_date,
    bb.return_date,
    b.title AS book_title,
    u.username AS username
FROM borrowed_books AS bb
JOIN books AS b ON b.book_id = bb.book_id
JOIN users AS u ON u.user_id  = bb.user_id;
