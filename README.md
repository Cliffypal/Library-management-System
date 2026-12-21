# Library Management System

An object-oriented C++ project created with junior high school mentees as an appreciation project. It helps the school library record and manage borrowing activities, reducing the difficulty of keeping student and book information organized.

## Features

- Record a user's name and the book borrowed
- Store the date the book was borrowed
- Track expected return dates
- Display saved borrowing information for easy reference
- Manage book return records

## Project Description

The system provides a simple way for library staff or users to enter the name of a borrower, select the book they picked from the library, and keep the related borrowing details. The program uses the borrowing date to support date-based return tracking and retrieves or displays the stored information when needed.

## Technologies

- C++
- Object-oriented programming concepts
- Code::Blocks project configuration

## How to Run

The project was developed for Windows and can be opened directly with Code::Blocks using `BookMS.cbp`.

To compile it on Windows with MinGW, open `BookMS.cbp` in Code::Blocks and build the project.

The application stores borrowing records in text files in the project directory:

- `studIDFile.txt`
- `studNameFile.txt`
- `bookIDFile.txt`
- `bookNameFile.txt`
- `libFile.txt`
- `dateFile.txt`

## Purpose

This project was designed to give junior high school mentees practical programming experience while providing a useful solution for recording school library activities.
