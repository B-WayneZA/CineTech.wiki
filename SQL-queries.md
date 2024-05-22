## Queries used for the functionality of the API:
1. Return all genres assoociated to a certain movie:  
`SELECT f.Title, g.Genre FROM Film_genre AS fg JOIN Genre AS g ON fg.Genre_id = g.Genre_ID JOIN Films AS f ON fg.Film_id = f.Films_id WHERE fg.Film_id = 1`
2. Return all genres associated to a certain serie:  
`SELECT s.Name, g.Genre FROM show_genre AS sg JOIN Genre AS g ON sg.Genre_ID = g.Genre_ID JOIN Shows AS s ON sg.Show_ID = s.Show_id WHERE sg.Show_ID = 1`
3. Return all ratings for a particular movie:  
`SELECT f.Title, fr.IMDB_score FROM Films AS f JOIN Rating AS fr ON f.Rating_ID = fr.Rating_ID WHERE f.Films_ID = 1`   

4. Return all information of a movie :  
`SELECT f.Title, g.Genre, r.IMDB_score, r.IMDB_votes, r.TMDB_popularity, r.TMDB_score, r.CineTech_Rating, f.Country, f.Description, f.Runtime, f.Release_Year FROM Films f JOIN Genre g ON f.Genre_ID = g.Genre_ID JOIN Rating r ON f.Rating_ID = r.Rating_ID`  

5. Return all information of a show:  
`SELECT s.Name , s.Seasons , g.Genre, r.IMDB_score, r.IMDB_votes, r.TMDB_popularity, r.TMDB_score, r.CineTech_Rating, s.Country, s.Description, s.Runtime, s.Release_Year FROM Shows s JOIN Genre g ON s.Genre_ID = g.Genre_ID JOIN Rating r ON s.RatingID = r.Rating_ID`  

6. Return all the urls of a movie:  
`SELECT f.PosterURL ,f.TrailerURL , f.ScreenshotURL FROM Films f`  

7. Return all the urls of a show:  
`SELECT s.PosterURL , s.TrailerURL , s.ScreenshotURL FROM Shows s`  

8. Return all the films from a specified year :  
`SELECT f.Title,f.Description,g.Genre,f.Country,f.Runtime,f.Release_Year,r.IMDB_score,r.IMDB_votes,r.TMDB_popularity,r.TMDB_score , r.CineTech_Rating FROM Films f JOIN Rating r on f.Rating_ID = r.Rating_ID JOIN Genre g ON f.Genre_ID = g.Genre_ID WHERE f.Release_Year = 1969`  

9. Return all the shows from a specified year :  
`SELECT s.Name,s.Seasons,s.Description,g.Genre , s.Country,s.Runtime,s.Release_Year,r.IMDB_score,r.IMDB_votes,r.TMDB_popularity,r.TMDB_score , r.CineTech_Rating FROM Shows s JOIN Rating r on s.RatingID = r.Rating_ID JOIN Genre g ON s.Genre_ID = g.Genre_ID WHERE s.Release_Year = 1969`  

10. Return film from a specific genre :  
`SELECT f.Title,f.Description,g.Genre,f.Country,f.Runtime,f.Release_Year,r.IMDB_score,r.IMDB_votes,r.TMDB_popularity,r.TMDB_score , r.CineTech_Rating FROM Films f JOIN Rating r on f.Rating_ID = r.Rating_ID JOIN Genre g ON f.Genre_ID = g.Genre_ID WHERE g.Genre = 'comedy' `  

11. Return show from a specific genre :  
`SELECT s.Name,s.Seasons,s.Description,g.Genre,s.Country,s.Runtime,s.Release_Year,r.IMDB_score,r.IMDB_votes,r.TMDB_popularity,r.TMDB_score , r.CineTech_Rating FROM Shows s JOIN Rating r on s.RatingID = r.Rating_ID JOIN Genre g ON s.Genre_ID = g.Genre_ID WHERE g.Genre = 'action' `  

12. Rating for a specific film with avg of the cineTech ratings should work the same way //CAN OUTPUT MORE ABOUT THE FILM AS "f.description" etc :  
`SELECT f.Title, r.IMDB_score, r.IMDB_votes, r.TMDB_popularity, r.TMDB_score, r.CineTech_Rating,(SELECT AVG(CineTech_Rating) FROM Rating WHERE Rating_ID = f.Rating_ID) AS CineTech_R FROM Films f JOIN Rating r ON f.Rating_ID = r.Rating_ID WHERE f.Films_ID = 1 `  

13. Rating for a specific show with avg of the cineTech ratings should work the same way  //CAN OUTPUT MORE ABOUT THE SHOW AS "s.Country" etc :  
`SELECT s.Name,s.Seasons,s.Description, r.IMDB_score, r.IMDB_votes, r.TMDB_popularity, r.TMDB_score, r.CineTech_Rating,(SELECT AVG(CineTech_Rating) FROM Rating WHERE Rating_ID = s.RatingID) AS CineTech_R FROM Shows s JOIN Rating r ON s.RatingID = r.Rating_ID WHERE s.Show_id = 1 `  

14. Check watchlist of a user:  
`SELECT w.films_id , f.Title ,f.Country ,f.Description,f.Release_Year ,w.show_id ,s.Name,s.Seasons,s.Country,s.Release_Year FROM watchList w JOIN Films f ON f.Films_ID = w.films_id JOIN Shows s ON s.Show_id=w.show_id WHERE user_id = 1 `  

15. User favourites:  
`SELECT v.films_id , f.Title ,f.Country ,f.Description,f.Release_Year ,v.shows_id,s.Name,s.Seasons,s.Country,s.Release_Year FROM favourites v JOIN Films f ON f.Films_ID = v.films_id JOIN Shows s ON s.Show_id = v.shows_id WHERE user_id = 1 ` 
 
16. Get what movie(s) or film(s) a director is linked to :  
`SELECT d.Dir_Name, f.Title , f.Description , f.Release_Year ,s.Name,s.Description,s.Release_Year FROM Director d JOIN Films f ON f.Films_ID = d.Films_ID JOIN Shows s ON s.Show_id = d.Shows_ID WHERE Dir_ID = 1`

17. Insert CineTech_Rating show:  
`UPDATE Rating AS r JOIN f.Rating_ID, (cr.Rating) AS avg_rating FROM CineTech_Film_Rating AS cr JOIN Films AS f ON cr.Films_ID = f.Films_ID GROUP BY f.Rating_ID ) AS subquery ON r.Rating_ID = subquery.Rating_ID r.CineTech_Rating = subquery.avg_rating`

18. Insert CineTech_Rating show:  
`UPDATE Rating AS r JOIN ( SELECT s.RatingID, AVG(cr.Rating) AS avg_rating FROM CineTech_Show_Rating AS cr JOIN Shows AS s ON cr.Show_ID = s.Show_id GROUP BY s.RatingID) AS subquery ON r.Rating_ID = subquery.RatingID SET r.CineTech_Rating subquery.avg_rating`