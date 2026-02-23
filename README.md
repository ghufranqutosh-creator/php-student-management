# Student CRUD Application

A simple PHP & MySQL-based student management system with Bootstrap UI and 3-tier architecture.

## Description

This project is a beginner-friendly web application that allows management of student records. It demonstrates database integration and CRUD operations using PHP, MySQL, and Bootstrap for a clean and responsive user interface.

## Features

- Add student records
- View student list
- Update student details
- Delete students
- Responsive UI using Bootstrap
- 3-tier architecture

## Tech Stack

- PHP
- MySQL
- Bootstrap
- HTML/CSS


CREATE DATABASE studentdb;

USE studentdb;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);


sudo chown -R www-data:www-data /var/www/html/student-crud-app
sudo chmod -R 755 /var/www/html/student-crud-app
