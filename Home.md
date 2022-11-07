Welcome to the CO452_java_jjazeena wiki!

We have been asked to develop a basic console application.We should code a basic application that is able to store a list of song object. Each song object should be able to store the  Song name, Artist name and Play count.

I have chosen 11 songs to add to the list. I have used add method to add songs and it successfully gave an output with the songs which I have stored.

Then I have used PrintLn method to Print the song list.

Created class called Songs.
I have given /t to give space between text and aligned appropriately.

**Testing:** solving problems.
When I am writing the coding I missed the "" for String, Then I have rectified the issue.

When I have doing 'for' I've missed the ; then it gave a syntax error. Then find out the mistake and rectified.

Tried if condition to display play count.

It successfully displays all 11 songs.
It successfully removes songs from the list.
I have used as follows;
 songs.remove(1);
 songs.remove(6);

It removed the 1st and the 6th song from the list and successfully displayed 9 songs out of 11. 

For the part 4:Print a list of songs over a given number; I have used for loop and then if condition as folows;


int playcount = 0;
      for(Songs song:songs)
      {
         if (playcount > 1000000);
        
          song.print();
          playcount++;  


