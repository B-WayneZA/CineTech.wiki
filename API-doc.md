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
# Respond body