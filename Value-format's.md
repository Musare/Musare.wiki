# Value format's
We have a lot of different values users can put in, like username's, station id's, station display names, station descriptions, etc. We can't allow everything in those value's. Username's can't have emoji's in them, and can't be 500 characters long for example. In this Wiki page, we write down all of the limitations for all the value's.

* User - Username ?Russian, Japanese, Chinese characters too? !Some user's have spaces or other characters in their name!
    * Length of 2 - 32.
    * Can have the values a-z, A-Z, 0-9, _, äëöïü, áéóíú, àèòìù, øåæ and ç.
    * Can not have any other special characters such as dots, comma's, emoji's, etc.
* User - Email ?Russian, Japanese, Chinese characters too?
    * Length of ???.
    * Can have the values ?.
    * Can not have ?.
* User - Password (before encrypting)
    * Length of 6 - 200.
    * Can have any value.
    * Must have at least one lowercase letter, one uppercase letter, one number and one special character.

* Station - Station id ?Russian, Japanese, Chinese characters too?
    * Length of 2 - 16.
    * Can have the values a-z, A-Z, 0-9, _, äëöïü, áéóíú, àèòìù, øåæ and ç.
    * Can not have any other special characters such as dots, comma's, emoji's, etc.
* Station - Display name ?Russian, Japanese, Chinese characters too? ?Allow special characters or not?
    * Length of 2 - 32.
    * Can have the values a-z, A-Z, 0-9, _, äëöïü, áéóíú, àèòìù, øåæ and ç.
    * Can not have any other special characters such as dots, comma's, emoji's, etc.
* Station - Description !Don't forget to escape html entities!
    * Length of 2 - 200.
    * Can have any character except for swastika's.


Still left TODO:
Songs
QueueSongs
Playlists
News
Reports