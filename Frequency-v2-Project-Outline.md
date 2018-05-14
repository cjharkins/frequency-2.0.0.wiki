# Welcome to the frequency-2.0.0 wiki!

Here I will outline the process Frequency has gone through, and future ideas.

##Frequency v1
Open source code: [Frequency v1](https://github.com/cjharkins/frequency)

![frequency v1](https://github.com/cjharkins/frequency-2.0.0/blob/master/resources/frequency_v1.png)

The first version of Frequency was an exercise in utilizing open API's, this version in particular I used 
[Dirble](https://dirble.com/) streaming radio. Frequency pulls in the top 20 newest stations streaming live, this means that every experience on Frequency would be an interesting journey that you have no control over, just like the good ol' days of music... well, if you were into listening to the radio.

Some things I didn't like =>
* User couldn't see what station he/she was currently listening to out of the options available i.e; (1/20... 15/20)
* User couldn't store stations in a favorites list (not really in-line with intent, but it was a requested feature)
* If a station had third party blocks on streaming of their station, the user couldn't know without opening up the console and viewing the error. (not user friendly in that aspect)

#So that's why I decided to work on a better experience, utilizing multiple sources into one service with Frequency v2

Final design look and feeling:

![frequency v2 final design](https://github.com/cjharkins/frequency-2.0.0/blob/master/resources/frequencyMockUp_new.jpg)

The new frequency will utilize Oauth2 access to Spotify and Napster, as well as retain the Dirble API and ShoutCast.

Frequency v2 will give the user the ability to swap "frequencies" on the fly. The ability to toggle back and forth between user accounts will allow users to maximize the amount of music options depending on their situation without having to use this/that platform and manage the individual applications.

###It started with a vision...

![frequency v2 wireframe lofi](https://github.com/cjharkins/frequency-2.0.0/blob/master/resources/IMG_1424.JPG)
![frequency v2 wireframe lofi](https://github.com/cjharkins/frequency-2.0.0/blob/master/resources/IMG_1425.JPG)
![frequency v2 thumbnail logo](https://github.com/cjharkins/frequency-2.0.0/blob/master/resources/IMG_1426.JPG)

###Then things got a little more complicated...

![frequency v2 prototype image](https://github.com/cjharkins/frequency-2.0.0/blob/master/resources/frequency_protoType_map.png)

##Play with the prototype [here!](https://xd.adobe.com/view/f29fc8c1-a882-492d-99c7-dc80f7c5a474/)

In the meantime, I've been building Frequency v2 in React/Node.js.

Stay tuned! 