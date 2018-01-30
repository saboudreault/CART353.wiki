# Title
Sentient Webpage (boring working title)

## Concept
A sentient webpage that is dependent on you to survive. You need to attend to it every now and then and spend time with it. The page will be created by the user, and will grow, evolve, wither and eventually die.

The webpage will be represented by _something_. Maybe a creature-like shape. Maybe something more abstract. Maybe just some kind of background. That _something_ will act as a tamagotchi pet; a virtual pet dependent on its "creator" to get fed, and maintained.

That _being_ will emulate sentient creature, and have thoughts displayed on screen as well as (pre-made) answers to the player.

## Sources & inspiration
* [Mountain - David O'Reilly](https://www.youtube.com/watch?v=N6dxrPLl9dQ)
![](http://cdn0.vox-cdn.com/assets/4691177/Mountain_2.png)

This game is an important source for two reasons. The first part of this very small game is about creating your mountain, a process that is presumably determined from intimate answers from you. Like for instance talking about your mother. Or drawing your childhood.

This is a radical departure from traditionnal character creators that propose --well, they propose actual _characters_ instead of mountains to begin with-- as much control as possible on the creation. Not only you get to decide what your avatar will look like, but its feature are mostly superficial. Face, body (and usually class), but that's it. Mountain asks cryptic questions that are most likely not used as input but, still, there _is_ an input. The input might more be some sort of ritual, but the emotional moment that is implied in searching in your memories is real, and this is something that I want to explore.

Mountains also _think_ (a concept further expanded in O'Reilly's follow-up Everything). The thoughts varies from humoristic shower thoughts, to existential dread. Assigning there silly insecure feelings to a mountain is a very interesting way for us to anthropomorphize them into actual "beings", and I would like to use that as well.

* [The Tamagotchi Effect - Wikipedia](https://en.wikipedia.org/wiki/Tamagotchi_effect)
![](https://cdn.vox-cdn.com/uploads/chorus_asset/file/9426949/hands3.jpg)

I think this is, conceptually, what interests me the most about tamagotchis. It was one of the first mainstream machines that showed how emotionally attached we can become to machines and software. This was made by having to consistently be a "good parent" to it, or else the creature would wither and die. The tamagotchi effect describes how symbiotic the relationship can become: the tamagotchi dies of no human are near, and humans might feel distressed if not near their tamagotchi.

* [Sharks and Danger - Alexisonfire](https://genius.com/Alexisonfire-sharks-and-danger-lyrics)

This is a song from my angsty teenage years that I still come back to once in a while. In it, there is a spoken-word segment in which a seemignly distress man confess a very intimate ritual: _"I've been keeping corresponence with my sanity, but I'm starting to lose interest in the letter-writing process"_.

When thinking on how I could integrate the concept of "food" in this project, I wanted to approach it more as a metaphor like, for example, sharing _food for thoughts_. The idea of "writing" to oneself is very appealing in itself, but I find it even more intriguing is you approach it as a correspondence. In the light of my project, having this kind of feedback is an interesting challenge, and still have no idea of the form that it might take.

Therapists will sometimes use this as a metaphor for taking care of your mental health, something in the line of "nourishing your inner self", or at least "keeping contact" with it, so that you can identify and act on what's going on inside. And maybe this is what I am looking for. Writing to the being. Now regardless of what you write, you do spend time writing, and that would be my point. Spending time typing, instead of clicking on buttons. 

* [Text - Playable](https://projects.playables.net/text/)

Speaking of text, this is how I would want to approach it. Simply mashing keys on your keyboard to make things appear. It would give me some autheurial control, but still make it as so the user wrote it to the _being_.

* [Coins - Playable](https://projects.playables.net/coin/)

My target visuals. Blank page; white noise soundscape; something in the middle. No buttons, no nothing. The only difference would be that I don't want to draw any of the assets -- they need to be generated with code.

## Similar work
* [Tamagotchis](https://www.ebay.com/b/Tamagotchi/1084/bn_1930328)
* [Mountain](https://www.youtube.com/watch?v=N6dxrPLl9dQ)
* [Wobbly Swarm](https://www.openprocessing.org/sketch/492096)
* [Teleporting Dots](https://www.openprocessing.org/sketch/462297)
* [3D SuperShapes](http://www.creativeapplications.net/linux/3d-supershapes-processing/46/)

## Computational components
### The _being_

The _being_ is the focal point of the program. The first computation aspect to it is that I don't want it to be "drawn", at least not in the traditional sense of the word. So no "assets" It will be drawn either as points, lines, ellipses, rect or all of the above. I also don't want to "draw" with code in a traditional way (ie. the owl exercises we did during CART253). It will most likely be an abstract shape, moving, morphing, changing color, etc.

### The creation

I want the _being_ to be "designed" by the user by having a questionnaire at the beginning of the simulation. The questionnaire will be made of random questions of cryptic nature (ex: _what are you thinking about right now?_, or _your childhood in one word_) that will not be computed. I might however track other things, like the time it took for the user to answer, or the number or words used, or the number of questions answered. The point is to draw the user emotionally with intimate questions, and give the illusion of a custom-made entity based on a part of us.

### The _food_

The _being_ will need to be _fed_, so this means the user needs to input something. If the food actually is writing, then I don't want to compute (or reward) what is being said. I rather want to compute the time spent writing, and maybe the frequency of writing. The _being_ will thus be sensitive to the commitment of the user as well as his or her attention.

### The feedback

I want to keep the idea of a "correspondence" between the _being_ and the user, so this means that only showing the creature getting better if the user is present or getting worse if the user is absent is not enough. This is where the project goes beyond a tamagotchi. I want the _being_ to be able to think (pre-made thoughts) and maybe to talk back to the user, not as a chatbot, but messages based on the user's time spent on the webpage.

### The environment

Haven't put much thought into that yet, but the environment doesn't necessarily need to be a white background.

## UML diagram
![](https://github.com/saboudreault/CART353/blob/master/img/UML.png)