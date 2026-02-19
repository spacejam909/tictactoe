# This is a simple tic tac toe game ! #
- This game has a 3x3 matrix with 9 squares to fill
- You win by making a straight line with 'X' or 'O'
- The 1st player goes first and the the 2nd 
- The game stars with the 1st player who's 'O'

# These are some of the function that are needed to run the game :
  * showboard(): this function is responsible for displaying the current state of the board.
  * showInstructions(): This displays the guide to playing the game.
  * initialise(): This function is used to display the dynamic moves of the game and set the moves with a corresponding empty cell.
  * declareWinner(): This declares who wins the game Computer or Human.
  * rowcrossed(), columncrossed(), diagonalcrossed(): These are used to check who wins the game ie.; which player crosses the row, column, or diagonal.
  * gameover(): this check. If any of the players win or the game draws.
  * makemove(): This updates the game board by the player move.
  * playtictactoe(): This is the main core of the game it checks everything like alternating between computer and human or checking to win or draw, etc.

