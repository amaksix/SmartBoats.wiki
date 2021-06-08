# Comparing two types of a pirate agents.

## Introduction
In this project are compared two AI, where one has more possibilities to mutate and earn point than another one. This prototype is based on the simple game called SmartBoats made in Unity by Yves Rebouças Serpa. There are two agents, Boat and Pirate. They are competing against each other in order to get more scores. Boats are getting scores by collecting Boxes which are locates all over the map. Pirates can get points by also collecting Boxes but also they can get point by destroying boats. There are short runs played after which the winner for each Agent type is chosen and is used for the next round generations. The goal of this project was to add new functionality to the Pirate Agent and compare it to the Base Pirate to see, how new Upgraded Pirates will perform.

## Evaluation Proposal
Compare the Ai utility performance of a new Pirate agent that can destroy other pirate ships by the amount of total point pirates will get per
round and the average individual amount of points for each pirate. New pirate ships will have random size. Sight and speed will be correlating
with size. A pirate agent with a bigger size will destroy the smaller pirate ship. A New Pirate ship will be compared to an old Pirate agent
which cannot destroy other pirate boats in the basic SmartBoats game in Unity.
There will be two different types of simulations run. First with the small amount of any type of objects to see how pirates are performing in
free space when they barely are able to contact with each other. The second simulation will be run with a high load of objects, to force
pirate ships cannibalisation, to make sure only the best of them stays, to measure their performance.

## Implementation
So as new functionality to the Updated pirates was chosen a possibility to destroy other pirates ships. But in order to decide which pirate can destroy and which will be destroyed, it was needed to base this on some value. That's why all pirate ships got assigned size value, which they could inherit from their parent with slight mutation. This value was assigned at the beginning of the simulation to each pirate ship with a random value between 50 and 150. In order to visualize that every time size got assigned or changed actual scaling of the Pirate ships got adjusted according to size value, but the formula scale * size/100. Rules were very simple, the bigger pirate ship can destroy the smaller pirate ship. There was also a little reality touch added since all ships have speed value and sight value, they were also made dependent on size, however, this was not a straight dependency they had an influencing factor for that. 
![](https://github.com/amaksix/SmartBoats/blob/61871fd97bb31d9afa73a3f15e1fe4b31a1d5141/DifferentshipSize.PNG)