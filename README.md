# Exp-04-Spring-Boot-with-REST-API-and-Hibernate-Integration

## AIM:
To develop a Spring Boot application to store and retrieve data from a Movies database using Object Relational Mapping (ORM) with Hibernate and expose it via REST APIs.

## ALGORITHM:
Create Spring Boot project with dependencies:

Spring Web

Spring Data JPA

H2 or MySQL Database

Configure application.properties with DB connection and JPA settings.

Create Movie entity with fields like id, title, genre, rating, and year.

Create MovieRepository interface extending JpaRepository.

Create MovieController to define REST endpoints for CRUD operations:

GET /movies

GET /movies/{id}

POST /movies

PUT /movies/{id}

DELETE /movies/{id}


## PROGRAM CODE (Main Files):
### application.properties
```
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```
### MovieEntity.java
```
package com.example.exp4.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import lombok.Getter;
import lombok.Setter;

@Entity
@Getter
@Setter
public class MovieEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String genre;
    private int year;
    private double rating;
}
```
### MovieRepository.java
```
package com.example.exp4.repository;

import com.example.exp4.entity.MovieEntity;
import org.springframework.data.jpa.repository.JpaRepository;

public interface MovieRepository extends JpaRepository<MovieEntity, Long> {
}
```
### MovieController.java
```
package com.example.exp4.controller;

import com.example.exp4.entity.MovieEntity;
import com.example.exp4.repository.MovieRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/movies")
public class MovieController {

    @Autowired
    private MovieRepository repo;

    @GetMapping
    public List<MovieEntity> getAllMovies() {
        return repo.findAll();
    }

    @GetMapping("/{id}")
    public ResponseEntity<MovieEntity> getMovieById(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    @PostMapping
    public MovieEntity addMovie(@RequestBody MovieEntity movie) {
        return repo.save(movie);
    }

    @PutMapping("/{id}")
    public ResponseEntity<MovieEntity> updateMovie(
            @PathVariable Long id,
            @RequestBody MovieEntity movieDetails) {

        return repo.findById(id).map(movie -> {
            movie.setTitle(movieDetails.getTitle());
            movie.setGenre(movieDetails.getGenre());
            movie.setYear(movieDetails.getYear());
            movie.setRating(movieDetails.getRating());

            return ResponseEntity.ok(repo.save(movie));
        }).orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteMovie(@PathVariable Long id) {
        if (repo.existsById(id)) {
            repo.deleteById(id);
            return ResponseEntity.ok().build();
        }
        return ResponseEntity.notFound().build();
    }
}
```

## Output
#### POST /movies
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/377b761e-ec7f-41e3-8f4e-79bd09837d84" />


#### GET /movies
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/9a5ea56d-e6a5-419f-80c6-a830c696c157" />

#### GET /movies/{id}
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/da1db64d-6216-4731-a07c-876a1e053e2c" />


#### PUT /movies/{id}
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/e52f30f3-5df1-4000-8e99-443950dcf774" />

#### DELETE /movies/{id}
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/db897319-e663-4be2-8ed1-a41f96eb9cad" />

## Result
The Spring Boot application was successfully developed to store and retrieve movie data using Object Relational Mapping (ORM) with Hibernate.
