# ABaDiS Devblog
#### 13072018
Most of the basic parts are added. I _just_ need to make everything interact with each other.

#### 19072018
I finally got a breakthrough in understanding this language. Debugging compiler errors is very hard if you don't properly know what you are doing, but everything makes more sense now. I successfully implemented a vector with pointers to Rooms and everything is working as it should, which is very nice. Actually it's not as hard as i thought and since I now know what these little beasts actually are much of the mystery is gone.
Today I added Name Generation for Streets, Corridors and Living Quarters and it went a little bit out of hand. There are now 47,628 unique names to be generated. Since every base will use about 200 at most there won't be any repetitions for sure. I may have to revamp the name generation for Rooms, because there are only 86 so far. I have some ideas on how to change this system, but i still have to write it down. I also thought about digitalizing my Notebook into this wiki, but I'm not 100% sure if this is useful in the long run.

#### 23072018
Working on this Monster has changed me. I started dreaming in code and think about this Project in every free Minute. Today I only wanted to implement one little feature I had in the back of my head and zoom. 4 and a half hours have gone by with nonstop coding. I'm really enjoying this since I understood so much. I'm still learning but I have a feeling I'm going somewhere.

#### 25072018
The Fighting System and the Base generation are almost done. The fighting needs some balancing as the winning ration right now is heavily ANARC favored with ca. 4:1 and very rarely a draw, i don't know exactly how i will fix that but maybe ANARC units should be weaker in general since most of them won't have prior combat training. I still need to implement hero auras and stuff, right now the Leader Units only have better stats than Goons and Troops.
The BaseGeneration is working properly now, but I need to spread out the priorities further and make a new Name Generation for low priority big rooms, as the current one is way too limiting.

#### 09082018
Everything is taking way longer than expected and many things I thought of as being Stretchgoals are actually very important for a working 1.0... Because I was on holidays I kinda lost the flow and had to relearn some concepts. Right now I'm a little exhausted but I can't afford to let it sit for a while, there are deadlines to meet.
In the current state I would be able to write a simple narrator and just write down all the fights happening in the base, but I'm too proud of the program to just do that. This is supposed to be more. 

I thought about the presentation of the story lately and boiled it down to two approaches. Either the narrator is an allknowing Entity and narrates everything thats happening, OR the Narrator picks one Leader at Random and tells his story, ending with his (inevitable) death. That would be more fun I guess, I can try out both in the future.

Right now I'm implementing some kind of 'Quest' System to have something for the Leaders to instead of mindlessly walking the hallways until they eventually run into each other and beat the shit outof themselves. Their actions should have a real impact on the overall story.

#### 05092018

**The Quest System**

The Quest System is responsible for the desires of the Agents roaming the base. If a Leader doesn't have a current quest his "quest" is to get a new one. Quests are divided in several categories: Personal, Military and Helping. The kind of quest a Leader is going to accept is determined by his personality. A pacifist Leader would never accept a military quest etc. These categories are further subdivided. Personal Quests contain _exploring_ and _recruiting_, military quests contain _securing_ and _hunting_ and helping quests contain _gathering ressources_ and _escorting VIPs_ for now. In the future I want to add some kind of _endgame quests_ which are really hard to fullfill and end the game, like destroying the whole base or ending the riots etc.

#### 19092018

I just mastered the biggest obstacle yet: Pathfinding through the base system. I implemented a pathfinding algorithm to finally let the agents traverse through the base. It was extremely demanding and I got the nice help of a friend to help me. After intensive testing I can say it works and I'm quite happy with the result. Now I can finish the Quest-System and finally work on the desire dispensing, the second to last step in this journey

## What I learned so far
#### 13072018
C++ is unforgiving. Many things I've learned from other languages don't apply here, but I'm eager to learn more. I slowly get the feeling iI'm missing out a lot because I haven't touched Pointers yet, because I don't know how to. This seems to hold me back a lot and would make a lot of things i have to work around easier. BUT: The modular structure of my program will ensure easy upgradability and reusabilty to mix everything up in the end.

#### 25072018
Thank my past self for commenting so much. Since I switched from explicit casts to mostly pointers I had to rwrite a shitload of old code in this to work properly with all the new things. I was able to clean up lots of crap I coded because I didn't know any better. I'm learning a lot and to love this language. I can't wait for this to really click in me and I'll be able to use it like I do processing right now.


[Back to Home](./Home)