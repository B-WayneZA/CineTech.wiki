# Functions
* Fetch movies/series information
* Sort and filter movies/series
* Rate a movie/show
* Share films/series
* Insert/Delete/Edit movie or show
* Login/Register user
* Add favourites and watchlists
* Setup custom collections
* Search for films/movies
* Get popular series/movies

# Request body
## Register   
    {
     "type": "Register",
     "name": "Bruce",
     "surname": "Wayne",
     "username": "Batman",
     "email": "maybeBats@cinetech.com",
     "password": "Batman120%",
     "admin": "true"
    }
    
## Login
    {
     "type": "Login",
     "email": "john.doe@example.com",
     "password": "securepassword"
    }
## Get all movies
    {
     "type": "GetAllMovies",
     "limit": 10,
     "sort": "release_date",
     "order": "DESC",
     "search": {
       "genre": "Action",
       "language": ["English"],
       "production_country": "USA"
      },
    "return": ["title", "genre", "release_date", "rating"]
    }

## Rate movie
    {
     "type": "AddRating",
     "item: "movie",
     "ID": 12,
     "rating": 5
    }

## Share film
    {
     "type": "ShareFilm",
     "apikey": "your_api_key",
     "username": "friend_username",
     "id": 12
    }

## Delete movie/show
    {
     "type": "Remove",
     "item": "movie",
     "title": "Movie Title"
    }

## Favourite
    {
     "type": "Favourite",
     "apikey": "1f9a0f9ee7d1984ecda1a68aeec0d2fa",
     "add": "true",
     "film_id": "5"
    }

## Add movies
    {
      "type": "AddMovies",
      "title": "Inception",
      "genreID": 1,
      "ratingArr": {
        "IMDB_score": 8.8,
        "IMDB_votes": 2000000,
        "TMDB_popularity": 83.45,
        "TMDB_score": 8.0
      },
      "country": "US",
      "description": "A thief who steals corporate secrets through the use of dream-sharing technology...",
      "runtime": 148,
      "year": 2010,
      "PostURL": "http://example.com/inception/poster.jpg",
      "VideoURL": "http://example.com/inception/trailer.mp4",
      "ScreenURL": "http://example.com/inception/screenshot.jpg"
    }
    {
      "type": "AddSeries",
      "title": "Breaking Bad",
      "genreID": 1,
      "ratingArr": {
        "IMDB_score": 9.5,
        "IMDB_votes": 1500000,
        "TMDB_popularity": 90.12,
        "TMDB_score": 9.2
      },
      "country": "US",
      "description": "A high school chemistry teacher turned methamphetamine producer...",
      "runtime": 47,
       "year": 2008,
      "seasons": 5,
      "PostURL": "http://example.com/breakingbad/poster.jpg",
      "VideoURL": "http://example.com/breakingbad/trailer.mp4",
      "ScreenURL": "http://example.com/breakingbad/screenshot.jpg"
     }

## Edits
    {
      "type": "EditMovie",
      "Films_ID": 4041,
      "country": "SA"
    }

# Respond body
## Get Shared
    {
      "status": "success",
      "timestamp": 1716382985,
      "data": [
          {
            "title": "Rocky II",
            "genre": "superhero",
            "rating": 3,
            "poster_url": "",
            "release_year": 0,
            "sender_username": "BlueRedGirl",
            "type": "movie"
          }
      ]
    }