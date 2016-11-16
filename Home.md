Welcome to the Self-Driving Car wiki!

My self-driving car journey start from 2005. In Discovery channel, for the first time I saw the self-driving car for real. At that time, there are some media coverage, such as http://www.pbs.org/wgbh/nova/darpa/ and Discovery channel, but not much. 
I am hooked immediately, even most people thought this is a far future and it is a money burning game. The participants like Stanford team and Carnegie Mellon University team had such deep pocket, each team may had over million dollar budget to spend. Actually in one of YouTube video, Sebastian Thrun said he spent $500,000 USD for that challenge, and his Stanford team won the first prize. 

When the second DARPA Urban challenge announced for 2007, I thought to join a Canadian team. At that time, there was a Canadian team AlbertBot in Nova Scotia. They are original from Alberta, so they named their robot "Albertbot" to remember their root. Eventually, we didn't made to the submission deadline. The project was dropped. But the good thing is, I personally made to the final event as visitor, in California, and witnessed the Urban challenge. Stanford team's car was the first one complete the urban drive. But Carnegie Mellon Team's car was interfered with display board, then moved to late departure, eventually, the CMU's robot had shortest time, and claimed the first place, Stanford got second place.

During the trip to California, I attended another robotic show. I met Steven Genter, the creator of Roborealm (http://www.roborealm.com/). Roborealm is an inexpensive computer vision program. At that time, the program is video only. The pipeline data processing structure made non-programmer background people (like me) life easier. Based on Core 2 Duo machine, normal webcam, and usb GPS unit, I could process the video at 10-15 fps, and send GPS log back to my web server. 
This software also controls servo board. Therefore, this is the central piece of my low budget self-driving car.

In those two DARPA Challenges, SICK long range Laser scanner dominated the sensor technology. Every team have used at least one SICK scanner. Without it, it seems mission impossible. But I want to do video camera only approach. There are few reasons:
1. Human driver don't need range finder to drive. It is vision only.
2. All kind of range finder will send sound wave or laser beam to the object, that means you are detectable by others. Passive vision will not that easy be detected.
3. Stereo vision may not be necessary. I don't have stereo vision, but I still can estimate the distance someway. So I am not the believer for LIDIA, range finder and stereo cameras. 
4. Light field camera is an interesting concept. We can adjust the focus and reconstruct the environment after the shoot. 
  
  
  