# Automatron

A game where you only have one move, your algorithm.  You are trying to kill your opponent's drone, they are trying to kill yours.

## The Concept
You have a square board with random walls.  
 1. You may break walls
 2. You may shoot in any direction (N,S,E,W,NE,SE,NW,SW)
 3. You may move one space in any direction (N,S,E,W,NE,SE,NW,SW)
 4. You may view your immediate surroundings (3x3 square) _should this be 5x5?_
 5. You may only do one thing at a time.
 
You must successfully navigate the game board and destroy your opponent with one shot before your opponent destroys you.  You will do this by building a console application.  Your console application will take the following input as its only parameter.

    {
      "view":[[]] _view to be decided_
      "magazine":20,
      "gamestatus":"InProgress",
      "winner":null
    }

Your algorithm will return only the following

 * "move [N|E|S|W|NE|NW|SE|SW]"
 * "shoot [N|E|S|W|NE|NW|SE|SW]"
 * "break [N|E|S|W|NE|NW|SE|SW]"
 * "view" 