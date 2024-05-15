1. Return all genres assoociated to a certain movie:  
_SELECT f.`Title`, g.`Genre` FROM `Film_genre` AS fg JOIN `Genre` AS g ON fg.`Genre_id` = g.`Genre_ID` JOIN `Films` AS f ON fg.`Film_id` = f.`Films_id` WHERE fg.`Film_id` = 1_
2. Return all genres associated to a certain serie:
_SELECT s.`Name`, g.`Genre` FROM `show_genre` AS sg JOIN `Genre` AS g ON sg.`Genre_ID` = g.`Genre_ID` JOIN `Shows` AS s ON sg.`Show_ID` = s.`Show_id` WHERE sg.`Show_ID` = 1_
3. Return all ratings for a particular movie:
_SELECT f.`Title`, fr.`IMDB_score` FROM `Films` AS f JOIN `Rating` AS fr ON f.`Rating_ID` = fr.`Rating_ID` WHERE f.`Films_ID` = 1_
