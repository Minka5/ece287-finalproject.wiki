 Welcome to the ece287-finalproject wiki!


### Background information, Overview of Project, & Theory:

The Prisoner's Dilemma is a fundamental concept in game theory that models situations where two players must choose between cooperation and defection without knowing what the other will do. The payoff of each player is dependent on the own's player decision and the player it is playing against. Both players want to get the highest payoff. In our particular game the payoffs are as follows: 
- If both cooperate --> Payoff for each is 3,3
- If both defect --> Payoff for each is 1,1
- If player A defect, but player B cooperates --> Player A (defects) receives payoff of 5, and Player B (cooperates) receives payoff of 0
- If player B defect, but player A cooperates --> Player B (defects) receives payoff of 5, and Player A (cooperates) receives payoff of 0

In theory, the equilibrium state (known as Nash Equilibrium) will be that both defect. Despite getting a lower payoff then if both had cooperated (3,3) instead of (1,1), the risk of not knowing what the other player will do and poteinetally getting a payoff of zero is too high. 

However, Nash equilibrium of both defect has the potential of being different, depending on if a player plays a certain strategy. We decided to implement 4 strategies: 

Strategy sets: Each player chooses to either cooperate or effect for each play.

- Tit for Tat --> Cooperate first round, 2nd round do whatever other player did last round (one move memory)

- Always cooperate --> Player Always cooperates

- Grudger --> cooperates until other player defect, then always defects (forever)

- Random-->  Uses LSFR to set random seed value, randomly player either defect or cooperate

FSM: 

![fsm](https://github.com/user-attachments/assets/2f783162-4a66-4c78-945c-ed998dc689ba)

For the board:

- SW[0] --> starts game 

- SW[1] --> dead switch

- SW[2] & SW[3] --> Player B 

- SW [4] & SW[5] --> Player A

Switch encodings (right to left) : 

- 00- Tit for Tat

- 01- LSFR (random)

- 10- Always cooperate

- 11- Grudger


*This was done on a DE1-SoC board, using Quartus (Quartus Prime 23.1std)

### Pictures and Videos:

Progress:

![first day](https://github.com/user-attachments/assets/f4cd74a3-65f5-4088-a1a2-4fc4a106f935)

![face](https://github.com/user-attachments/assets/b44a5fbd-a76d-4795-9942-fc2bd0a6a81a)

- https://youtube.com/shorts/9WFCuGkdGXE?si=LjSqvEacrdCuuzAW

- https://youtube.com/shorts/nTqDvDoRiOI?si=Am5-U72kpwI9pmjr

- https://youtube.com/shorts/V-kCBvTsMLo?si=U18OzXavtT2_-cDk

- https://youtube.com/shorts/fAj1m3IvHPc?si=kU3ahYjjmmtCGxDF

Final image:

![final](https://github.com/user-attachments/assets/a21151e8-d1f5-4dc4-9abd-f9af171ff26e) 




### Things we would change/add: 

- Payoff matrix on the screen. It would be nice to have a visual representation of what type of payoffs both players would get. 
- Different seed values for both players on the random strategy. Currently when both players have their strategy set to random, they both have the exact same sequence of either defecting or cooperating. (done, after live demo!)
- end state for the game (actually done.. yay!)
- Pavlov strategy --> If your last action gave you a good result → do the same thing again or 
If your last action gave you a bad result → do something different.  We wanted to add this strategy set but we would have needed to add a 3rd bit, since we already filled up all the options for Switches (2 switches for each player, would have needed to added 3 switches)
- end game stats: what was played most, which strategy had the highest payoff, etc..



### Citations, References, and people we want to thank:

- Dr. Jamieson's VGA driver 
- Chatgpt & Cluade.ai for helping us explain errors, give ideas, write code we didn't know how to  write, and show us how to display stuff on VGA.
- This youTube video: https://www.youtube.com/watch?v=mScpHTIi-kM
- And this paper: The Evolution of Cooperation by Robert Axelrod and William D. Hamilton
- We also want to thank Alba and Ben for showing us how they set up their filing system for the final project, spending MANY late nights together, and  helping us fix problems they had already had and figured out.


this wiki was written by Madelyn 
the FSM was drawn by Nate