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
    
## Login for admin
    {
     "type": "Login",
     "email": "john.doe@example.com",
     "password": "securepassword"
     "admin":"true"
    }
## Login for user
    {
     "type": "Login",
     "email": "john.doe@example.com",
     "password": "securepassword"
     "admin":"false"
    }
## Get all movies
    {
     "type": "GetAllMovies",
     "limit": 10,
     "search": {
       "genre": "Action",
      },
    "return": "all"
    }
## Get all Shows/Series
    {
     "type": "GetAllSeries",
      "limit": 100,
       "search" : {
        "year": "2002"
         },
      "return": "all"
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

## Get Shows
    {
    "status": "success",
    "timestamp": 1716654740,
    "data": [
        {
            "Name": "Heartland",
            "Seasons": 15,
            "Genre": "action",
            "IMDB_score": "6.5",
            "IMDB_votes": 259,
            "TMDB_popularity": "1.48",
            "TMDB_score": "5.3",
            "CineTech_Rating": null,
            "Country": "CA",
            "Description": "Life is hard on the Flemings' ranch in the Alberta foothills where abused or neglected horses find refuge with a 
             kind, hard-working family. Debts abound and the bank is about to foreclose. Can they keep the ranch running?",
            "Runtime": 42,
            "Release_Year": 2007
         },

## Get all favourites 
#
response body :
{
    "status": "success",
    "timestamp": 1716944948,
    "data": [
        {
            "id": 12,
            "type": "film",
            "Title": "Richard Pryor: Live in Concert",
            "Country": "US",
            "Description": "Richard Pryor delivers monologues on race, sex, family and his favorite target—himself, live at the Terrace Theatre in Long Beach, California.\r\n",
            "Release_Year": 0
        },
#
        {
            "id": 2,
            "type": "film",
            "Title": "Grease",
            "Country": "US",
            "Description": "Australian good girl Sandy and greaser Danny fell in love over the summer. But when they unexpectedly discover they're now in the same high school, will they be able to rekindle their romance despite their eccentric friends?\r\n",
            "Release_Year": 0
        },
#
        {
            "id": 9,
            "type": "film",
            "Title": "Heroes",
            "Country": "US",
            "Description": "A Vietnam veteran suffering from post traumatic stress disorder breaks out of a VA hospital and goes on a road trip with a sympathetic traveler to find out what became of the other men in his unit.\r\n",
            "Release_Year": 0
        },
#
        {
            "id": 11,
            "type": "film",
            "Title": "Cairo Station",
            "Country": "EG",
            "Description": "Qinawi, a physically challenged peddler who makes his living selling newspapers in the central Cairo train station, is obsessed by Hanuma, an attractive young woman who sells drinks. While she jokes with him about a possible relationship, she is actually in love with Abu Siri, a strong and respected porter at the station who is struggling to unionize his fellow workers to combat their boss' exploitative and abusive treatment.\r\n",
            "Release_Year": 0
        },
#
        {
            "id": 14,
            "type": "film",
            "Title": "Prince",
            "Country": "IN",
            "Description": "To better himself, a spoiled prince temporarily assumes a commoner's identity. But he soon learns his palace has been gifted to his father's new wife.\r\n",
            "Release_Year": 0
        },
#
        {
            "id": 20,
            "type": "film",
            "Title": "Professor",
            "Country": "IN",
            "Description": "Sita devi is a very strict aunt for a number of young ladies, and does not allow them to fraternize with males. Along comes Pritam disguised as an elderly Professor Khanna to break every possible rule of the aunt\r\n",
            "Release_Year": 0
        }
    ]
}