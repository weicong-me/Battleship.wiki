# Writing to a text file
See the following page:

[https://msdn.microsoft.com/en-us/library/8bh11f1k.aspx](https://msdn.microsoft.com/en-us/library/8bh11f1k.aspx)

# Reading from a text file
See the following page:

[https://msdn.microsoft.com/en-us/library/ezwyzy7b.aspx](https://msdn.microsoft.com/en-us/library/ezwyzy7b.aspx)

# Important notes
* Use forward slashes ("/") as the directory separator in path names. Do **not** use backward slashes ("\"), as these only work on Windows, and will fail on UNIX-like operating systems (e.g. macOS and Linux).
* Use relative file paths, **not** absolute paths. For example, rather than referring to @"C:/Users/Anchit/Desktop/Battleship/battleships_cs/bin/Debug/x86/Resources/highscores.txt", simply refer to "Resources/highscores.txt".
