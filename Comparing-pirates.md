# Comparing two types of pirate agents.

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

## Results
A different version of pirates was run separately from each other, and in order to make sure that they got tested in the same environment and cases, seeds for randomness were used. This will also allow us to see how changes in the pirates have affected boats. In order two see how pirates perform in a different situation there would be two different simulations runed, one with a low amount of boats and another one with big amount. 
For the first run, these parameters were used:
* Round Time: 25s
* Boxes in the area: 150
* Boats in the area: 10
* Pirates in the area: 5
* Mutation chance: 35
* Mutation factor: 2
This how it looked like in the simulation. 
![](https://github.com/amaksix/SmartBoats/blob/a783cf04944f636d992d66c1cc51fd2de3857bf5/LowLoad.PNG)

This made it almost impossible for the pirates to contact each other so let's see what were the results of the simulation.
![](https://github.com/amaksix/SmartBoats/blob/a783cf04944f636d992d66c1cc51fd2de3857bf5/Low%20load%20run.PNG)

It's barely visible the difference between the pirate ships, however, it seems like boats had a bit more space against the updated pirate agent, that's probably because updated pirate agents were doing worse in that scenario than default once. 

![](https://github.com/amaksix/SmartBoats/blob/a783cf04944f636d992d66c1cc51fd2de3857bf5/Low%20load%20Only%20Pirates.PNG)

This chart is the same as on above but only boats are removed so we can have a better look at what is happening here. It seems like default pirates are doing better than updated in the total amount of points per round. Seems like updated pirates are progressing slower in free space than the default pirates do. But since there is still a chance that updated pirates are reducing their amount and total scores per round because of that it's needed to check another chart which will show how pirate ship are doing individually on average per round.
 
![](https://github.com/amaksix/SmartBoats/blob/a783cf04944f636d992d66c1cc51fd2de3857bf5/LowLoadAveragePerPirate.PNG)

Well, even here it seems like updated pirates are worse than default pirates in free space where there is almost no collision happening between pirate ships.

For the second test, there will be a run simulation with a big amount of agents. These parameters were used for this simulation:
* Round Time: 25s
* Boxes in the area: 150
* Boats in the area: 120
* Pirates in the area: 120
* Mutation chance: 35
* Mutation factor: 2

This how it looked like in the simulation.
![](https://github.com/amaksix/SmartBoats/blob/a783cf04944f636d992d66c1cc51fd2de3857bf5/BigLoad.PNG)

![](https://github.com/amaksix/SmartBoats/blob/a783cf04944f636d992d66c1cc51fd2de3857bf5/BigLoadRun.PNG)

In this second test run chart, we can see that in total per round default pirates are doing better and also completely destroying all the boats because for almost more than half of the generations boats against default pirates haven't scored a single score. Boats against updated pirate were doing a bit better probably because there was more room for movement since pirates would destroy each other. Updated pirates are scoring less in total per round because probably at least half of them is destroyed and their score was not counted. Also, we can see that after a certain point default pirates are stable in the number of points they are making per round. This is happening because there is simply nowhere to get point from since boxes and boat are limited and they can't destroy each other, so basically they have reached the top number and stayed at this level. 

![](https://github.com/amaksix/SmartBoats/blob/a783cf04944f636d992d66c1cc51fd2de3857bf5/BigLoadAveragePerPirate.PNG)  

In this chart, we can see that default pirate stays at the same level all the time, which was obvious from the previous chart. However, we can see that as the individual updated pirated becomes better and better.   

## Conclusion
 Update changed the behaviour of the pirate ship. On the small load, updated pirates are doing the same or slightly worse than default pirates because the new mechanic of destroying other ships isn't really getting involved, since they can barely see and contact each other. When there was a big load, updated pirates, started to score way less as the team, but the ones which survived that, are showing a stronger pace than Default ships. Actually a big load after approximately 20 generations for default ship there was no room left for improving the performance when updated ships could improve if there probably would be 100 generations more.
