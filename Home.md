Welcome to the coupled-sim wiki!

## Week 2
The entire group installed unity and forked the coupled sim repository.
### Idea - What will we research on?
The group brainstormed on a few research topics. One of which was pedestrian-vehicle interaction. In this experiment, we are intersted to know what the pedestrian looks at when looking at a AV. Is it 
* the 'supposed' driver sitting on the driver seat, 
* the passenger next to him or
* a screen mounted in the front of AV that has eyes.

## Week 3
The main focus of this week was to learn the basics of unity. 
### Things that we learnt about unity
* We got to understand a basic overview of hierarchy of unity ( i.e. scene is parent, then game object, then components etc.). 
* Additionally, we learnt how to navigate around the map, view objects and its properties and were able to drive a car in the given environment. 
* We also were able to conduct sessions where one of our group member was the host and other two were clients. This was done on 3 separate systems. Along with that, we were able to assign roles for different clients (One was driver, other was pedestrian). The demo example provided in the coupled-sim repository was used to conduct these sessions. 

### Things yet to be learned
* We still need to understand how to add custom objects in a scene. 
* We also need to learn how scripts in unity work so that we can program a car to behave autonomous. 

Apart from that, the group will explore on more scenarios to apply the course learnings apart from the idea discussed in week 2. 

## Week 4
Many ideas were brainstormed. The main thing we Wanted to decide is whether our situation should be AV to pedestrian or AV to passenger. We finally settled on a situation that can solve one of the many critical problem of AV adoption. That is how to hand over the control to the human driver in emergency situation. There can be a screen inside in front of the driver where it indicates how confident the autonomous vehicle is in what it is doing. 

So there are three stages of the confidence of the autonomous vehicle. The highest level is the confident level the second is just confused level and the third is a breakdown level. 

The confident level means the AV knows what it's doing and the passenger or the driver can just relax. The confused level is like the AV is not really sure what it should do. so maybe it's seen a cone and it doesn't whether it's a car or a cone. 
The third is a breakdown level where the driver MUST TAKE OVER as the AV software is broken.

So the benefit of having these three stages is that when the av is on a confused level the driver should be alert to take over. It's an intermediate step before fully taking over the car. 

Also in the confused level, AV can ask driver what to do (like select a choice) so driver is helping AV decide in that level. We imagine situations like if AV is taking things too safe and due to that it doesn't overtake even if there is huge gap, it can just confirm overtake from driver.

So the group members have delegated tasks where one member will work on the interior design and the other member will work on the scripts that will dictate how the car will behave in various situations. Then based on the situation, the confident, confused and breakdown level will be flashed on the screen and we hope to see how easy is it for driver to react compared to a traditional AV which will inform the driver to take over in the last second of an emergency.

## Week 5
This week we thought of expanding/optimizing the scenarios and how we can implement these ideas into unity. So we had our 3 level idea where the car is confident, in doubt or doesn't know what to do at all. We expanded this idea by how to show this to the 'passenger' of the car. In the first case when it's confident we don't warn the passenger at all of course. However in the second case we will warn the driver and ask it to pay attention however overtaking is not needed but only extra supervision is needed. It's an intermediate step before fully taking over the car. In the last case the car will immediately warn the driver and asks to take over since it doesn't know what to do.

Looking at task division, we are all still working on our separate task which we divided last week. These where adding a car in unity's main scene and editing the interior of the car to live up to our 3 level idea mentioned before. Next to that, we try to add waypoints in the map so that we can create our own path of the AV which will lead into scenarios where we can cope with these 3 different levels. 

For the demo day, we plan on showcasing two simulation - one player will be controlling a standard AV with no confidence level indication (it just gives direct override order to driver without warning) and the other player will control the new AV we developed. Both the vehicle will be subject to the same uncertain situation where we would compare which vehicle avoids the crash. If both avoid crash, we can compare the reaction time of both players. 

## Week 6
This week was all about implementing our idea into Unity and thinking of next steps/situations. Firstly we have implemented the 3 levels in the car by adding a tablet screen in the car which can show three different messages: a green 'confident', a yellow 'be alert' and a red 'take over'. Besides we have worked on making waypoints for the car to follow as a route through the city, however we did not manage to do this completely yet. Next to that, we have looked into how to get the feedback from the user for example how long does it take for the player to take over. This will quantify the reaction time of the player with and without the 3 level warning system.

After that we thought of the next to do's, firstly the situations where we can show the three different messages. For the yellow be alert message we were thinking of a situation where the AV is unsure, for example when a pedestrian is crossing the street holding a bicycle. The AV will stop however it will ask the driver to pay attention since it is unsure in categorizing what it sees. Then for the red take over message we where thinking of something really rare where the vehicle does not know how to cope with the situation, think of a plane fallen of a trailer blocking the road. In this case the driver has to help to get it to save spot, for example via the sidewalk. 

Next week we will look more into the different kind of messages and the corresponding situations. Besides we would like to add more features to the interior which can warn the driver next to the tablet screen. We will also try to finalize the waypoint circuit along these multiple situations and finally we will be looking into how to implement gathering the user input data through Unity, there should be a predefined function for that in Unity.

