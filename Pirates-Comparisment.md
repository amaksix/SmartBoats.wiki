# Camparismant of two different pirates types
## Introduction
In this project are compared two AI, where one has more possibilities to mutate and earn point than another one. This prototype is based on the simple game called SmartBoats made in Unity by Yvens Rebouças Serpa. There are two agents, Boat and Pirate. They are competing against each other in order to get more scores. Boats are getting scores by collecting Boxes which are locates all over the map. Pirates can get points by also collecting Boxes but also they can get point by destroying boats. There are short runs played after which the winner for each Agent type is chosen and is used for the next round generations.
The goal of this project was to add new functionality to the Pirate Agent and compare it to the Base Pirate to see, how new Upgraded Pirates will perform.

## Implementation
So as new functionality to the Updated pirates was chosen a possibility to destroy other pirates ships. But in order to decide which pirate can destroy and which will be destroyed, it was needed to base this on some value. That's why all pirate ships got assigned size value, which they could inherit from their parent with slight mutation. This value was assigned at the beginning of the simulation to each pirate ship with a random value between 50 and 150. In order to visualize that every time size got assigned or changed actual scaling of the Pirate ships got adjusted according to size value, but the formula scale * size/100. Rules were very simple, the bigger pirate ship can destroy the smaller pirate ship. There was also a little reality touch added since all ships have speed value and sight value, they were also made dependent on size, however, this was not a straight dependency they had an influencing factor for that. 
## Results
A different version of pirates was run separately from each other, and in order to make sure that they got tested in the same environment and cases, seeds for randomness were used. This will also allow us to see how changes in the pirates have affected boats.
For the first run, these parameters were used:
* Round Time: 5s
* Boxes in the area: 150
* Boats: 30
* Pirates: 20
* MutationFactor 5
* MutationChance 35
