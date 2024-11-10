# Movie Ticket Booking System

This project, developed by two students, aims to create a backend system for a movie ticket booking platform. It allows users to search for movies, book tickets, make payments, and view their booking history. The project is built using Java and the Spring Boot framework.

## Features
* **Browse Movies**: View a list of available movies.
* **Search and Filter**: Search for movies by title, date, location, genre, or movie ID.
* **Movie Details**: Access detailed movie information such as title, director, description, genre, date, location, total seats, available seats, and ticket price.
* **Book Tickets**: Book tickets by specifying the movie ID, quantity, and total price.
* **Booking History**: View a history of your bookings, including movie details, number of tickets booked, and total price.
* **Admin Functions**: Admin users can add, delete, or update movie details.

## Technologies
- Java
- Spring Boot
- Spring Data JPA
- Postman
- PostgreSQL
- Docker

## API Endpoints
* **GET /movie**: Retrieve a list of all movies.
* **GET /movie/{id}**: Get detailed information about a specific movie.
* **GET /movie?genre=Drama**: Get movies filtered by genre.
* **GET /movie?date=2024-05-10**: Get movies available on a specific date.
* **GET /movie?title=Whiplash**: Get movies filtered by title.
* **GET /movie?location=Cineplexx**: Get movies available at a specific location.
* **GET /movie/booking/history**: Retrieve the booking history of the user.
* **POST /movie**: Add a new movie.
* **POST /movie/booking/{movieId}/{tickets}/{payment}**: Create a new booking.
* **DELETE /movie/{movieId}**: Delete an existing movie.
* **PUT /movie/{movieId}**: Update movie details.
