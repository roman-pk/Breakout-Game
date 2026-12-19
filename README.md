# Breakout Game

My version of the classic arcade game Breakout, built with Python's built-in `turtle` graphics module. It was the Day 86 portfolio project of the *100 Days of Code: The Complete Python Pro Bootcamp* course.

## Run it

Needs Python 3 with Tkinter (included with the python.org installers). There are no other dependencies.

```bash
python3 main.py
```

## How to Play

- Use the left and right arrow keys on the keyboard to move the paddle.
- Press the space bar to release the ball at the beginning of the game or after losing a life.
- Use the paddle and ball to clear bricks from the screen without losing all your lives.
- Earn points by breaking bricks. Each colored brick has a different point value.
- The ball speed increases after breaking 4 bricks, 8 bricks, the first collision with the orange brick, and the first collision with a red brick.
- The paddle will shrink to half its size when the ball hits the top wall.
- You have three lives to complete the objective. You will lose a life each time the ball passes the paddle.
- Have fun!

## Future Improvements
- Update the BlockManager class to create two rows of blocks for each color instead of a single row. 
- Ability to restart the game without restarting the app when the game ends.
- Ability to enter user_name and then save the score to CSV file and display leadership board at the beginning or end of the game. 
- Intro screen that allows user to either view "How to Play" instructions or start the game. 
