# Read in DuckChess games

Download the repository (obviously)

open git

type ```cd ``` and then wherever you downloaded it to

then type ```git checkout a06c34c241ebc9c81ddc11c624cb4022756c652a``` to get the last branch where I KNOW that duckchess parsing works

There are some bugs with normal parsing in that version, so it wont work 100% of the time

Set the startup project to ```PerftTester()```

Run the project

Type ```directory``` and click enter

Then paste in a directory with a folder of all your duckchess games, it will try to read them all and print out the result. If it fails, it will print out 'failed with PGN...' which it will never do (hopefully)

I am still working on the stockfish analysis branch, to see the last working version, you will need to do the same steps, except checkout this commit: ```d531f591b22c414a80ed10a553a75109989f9393```

and you'll wanna run the ChessApp form