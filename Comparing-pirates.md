# Comparing two types of pirates.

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
