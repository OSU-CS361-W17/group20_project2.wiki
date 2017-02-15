# Blank Screen (Start Screen)
![Blank](http://web.engr.oregonstate.edu/~olesona/cs361/proto/blank.jpg)

# Regular Screen (Middle of Game)
![Mid](http://web.engr.oregonstate.edu/~olesona/cs361/proto/mid.jpg)

# Error Screen (Upon Error)
![Error](http://web.engr.oregonstate.edu/~olesona/cs361/proto/error.jpg)

# Justifications
With our paper prototype, we chose to implement four main features. Each of these improvements addresses a usability-based issue with our target population in mind:

* **Restructure the page.** In the original version, the game's features were confusingly and unintuitively laid out. For instance, the user had to scroll to get to the firing feature. We designed the page around a three-column layout and (more importantly) we will try to fit everything on one page. This will eliminate the need for the user to scroll to access certain features, improving the visibility of the user's options and helping them know what actions they can take.
* **Handle errors and display error messages.** The original game did not constrain users from taking "incorrect" actions, such as firing twice at the same spot or trying to place a ship off the board. We will implement error checking and handling, which prevents users from taking incorrect actions. By preventing users from taking bad actions and by alerting them when they do so, we improve the system's robustness. In addition, by alerting the user when they have done something wrong, we provide informative feedback. 
* **Let the user click on the board to fire and scan.** Before this, the user would have to count rows and columns to determine which square they wanted to fire at. This process placed unnecessary mental strain on the user and was also fairly error prone, as users might not count over the correct number or accidentally switch the rows and columns. To fix this, we will allow the user to click directly on the board to select which square they'd like to aim at. This reduces cognitive load on the user and provides a much more intuitive way for them to interact with the board.
* **Indicate hits, misses, and ships with icons.** This change was made specifically with our target user, Dub, the colorblind college student, in mind. The game currently indicates hits and misses by painting squares red or green depending on the result of the shot. This is an obstacle for colorblind users - if they can't distinguish between red and green, they won't be able to tell if the shot was a hit or a miss. To address this, we will add icons that distinguish hits and misses from each other so that color is not the only indicator of status. This change will improve accessibility for our target population and increase usability for all players in general.
