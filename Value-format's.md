# Value format's
We have a lot of different values users can put in, like username's, station id's, station display names, station descriptions, etc. We can't allow everything in those value's. Username's can't have emoji's in them, and can't be 500 characters long for example. In this section, we write down all of the limitations for all the value's.

* User - Username !Some user's have spaces or other characters in their name!
    * Length of 2 - 32.
    * Can have the values a-z, A-Z, 0-9 and _.
    * Can not have any other special characters such as dots, comma's, emoji's, etc.
* User - Email !Should be improved in the future!
    * Length of 3 to 254
    * Must start with one character, followed by an @, follow by a domain. A domain consists of either text followed by a dot followed by text (text.text), or text followed by a dot followed by text followed by a dot followed by text (text.text.text).
    * Can not have any non-ascii characters.
* User - Password (before encrypting)
    * Length of 6 - 200.
    * Can have any value.
    * Must have at least one lowercase letter, one uppercase letter, one number and one special character.

* Station - Station id
    * Length of 2 - 16.
    * Can have the values a-z, 0-9 and _;
    * Can not have any other special characters such as dots, comma's, emoji's, etc.
* Station - Display name ?Allow special characters or not?
    * Length of 2 - 32.
    * Can have the values a-z, A-Z, 0-9 and _.
    * Can not have any other special characters such as dots, comma's, emoji's, etc.
* Station - Description !Don't forget to escape html entities!
    * Length of 2 - 200.
    * Can have any character except for swastika's.

* Song/QueueSong - Title
    * Length of 1 - 64.
    * Can have any ASCII character.
    * Can not have any other special characters such as emoji's.
* Song - Artists
    * Size of 1-10.
* QueueSong - Artists
    * Size of 0-10.
* Song/QueueSong - Artist
    * Length of 1 - 32.
    * Can have any ASCII character.
    * Can not have any other special characters such as emoji's. Can not be named NONE.
* Song - Genre
    * Length of 1 - 16.
    * Can have the values a-z, 0-9 and _;
    * Can not have any other special characters such as dots, comma's, emoji's, etc.
* QueueSong - Genre
    * Length of 0 - 16.
    * Can have the values a-z, 0-9 and _;
    * Can not have any other special characters such as dots, comma's, emoji's, etc.
* Song - Thumbnail
    * Length of 8 - 256.
* QueueSong - Thumbnail
    * Length of 0 - 256.

* Playlist - Display name
    * Length of 1 - 16.
    * Can have any ASCII character.
    * Can not have any other special characters such as emoji's.

* Report - Description
    * Length of 0 - 400.
    * Can have any ASCII character.
    * Can not have any other special characters such as emoji's.

Still left TODO:
News

# Limits
There always has to be limits. For obvious reasons, we can't allow users to create an infinite amount of stations. Here we write down the limitations (except for value limitations).

* Community Stations
    * Users can have a maximum of 3 community stations.
    * Queues can only be 3 hours long (total of the duration of all songs in the queue).
    * Users can only queue 15 minutes of songs (total of the duration of all songs per user).
    * Users can only queue 3 songs in total but only 2 songs in a row.

* Playlists
    * Max 10 playlists per user.
    * Max 2000 songs per playlist.
    * Max length per song is 3 hours.

Still left TODO:
Rate limiting