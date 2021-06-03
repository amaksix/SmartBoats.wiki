# Camparismant of two different pirates types
## Introduction
In this project are compared two AI, where one has more possibilities to mutate and earn point than another one. This prototype is based on the simple game called SmartBoats made in Unity by Yvens Rebouças Serpa. There are two agents, Boat and Pirate. They are competing against each other in order to get more scores. Boats are getting scores by collecting Boxes which are locates all over the map. Pirates can get points by also collecting Boxes but also they can get point by destroying boats. There are short runs played after which the winner for each Agent type is chosen and is used for the next round generations.
The goal of this project was to add new functionality to the Pirate Agent and compare it to the Base Pirate to see, how new Upgraded Pirates will perform.

## Implementation
So as new functionality to the Updated pirates was chosen a possibility to destroy other pirates ships. But in order to decide which pirate can destroy and which will be destroyed, it was needed to base this on some value. That's why all pirate ships got assigned size value, which they could inherit from their parent with slight mutation. This value was assigned at the beginning of the simulation to each pirate ship with a random value between 50 and 150. In order to visualize that every time size got assigned or changed actual scaling of the Pirate ships got adjusted according to size value, but the formula scale * size/100. Rules were very simple, the bigger pirate ship can destroy the smaller pirate ship. There was also a little reality touch added since all ships have speed value and sight value, they were also made dependent on size, however, this was not a straight dependency they had an influencing factor for that. 
![](https://github.com/amaksix/SmartBoats/blob/master/DifferentshipSize.PNG)

## Results
A different version of pirates was run separately from each other, and in order to make sure that they got tested in the same environment and cases, seeds for randomness were used. This will also allow us to see how changes in the pirates have affected boats.
For the first run, these parameters were used:
* Round Time: 5s
* Boxes in the area: 150
* Boats: 30
* Pirates: 20
* MutationFactor 5
* MutationChance 35
![](https://github.com/amaksix/SmartBoats/blob/master/defaultSettings.PNG)

So from the first run, it seems that updated pirates are doing slightly better than default once, but the difference is not significant so they are doing almost the same. However, it seems like boats against updated pirates are doing better because probably pirated are now also busy destroying each other, which probably opens more space for boats to grind points. Due to the tiny difference between the two versions of pirates, it was decided to increase the round timer to 10 instead of 5 to see if there is actually a difference.
![](https://github.com/amaksix/SmartBoats/blob/master/IncreasedTimer.PNG)

From the second chart, we can see that there is basically no difference between Updated pirate and the default one for scores per round. The only difference is that Updated pirate seems to have a slightly better start but then it got stuck between 100 and 150 points per round, as default pirate make the same. This is probably due to the updated pirates decreasing amount. Even though one updated pirate is making more points than the default one, at the end of the round there is way less updated pirates on the board which makes it almost equal to the final round score. However, we can see that boat now are not doing so well against updated pirates. This can be due to the fact that now updated pirated have more time to run after boats when there are fewer pirates around, so it seems like it is making it hard for them to earn points because usually, boats were making more point per round than any type of pirates with smaller round time, but when timer got increased, boats were equal in points with Updated pirates, which also make me think that if round time would be increased, it would be even more harder for boats, and probably they would make less points that pirates. 
 