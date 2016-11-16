Welcome to the Self-Driving Car wiki!

I am so excited about my self-driving car class is going to start within 12 days. 

My self-driving car journey start from 2005. In Discovery channel, for the first time I saw the self-driving car for real. At that time, there are some media coverage, such as http://www.pbs.org/wgbh/nova/darpa/ and Discovery channel, but not much. 
I am hooked immediately, even most people thought this is a far future and it is a money burning game. The participants like Stanford team and Carnegie Mellon University team had such deep pocket, each team may had over million dollar budget to spend. Actually in one of YouTube video, Sebastian Thrun said he spent $500,000 USD for that challenge, and his Stanford team won the first prize. 

When the second DARPA Urban challenge announced for 2007, I thought to join a Canadian team. At that time, there was a Canadian team AlbertBot in Nova Scotia. They are original from Alberta, so they named their robot "Albertbot" to remember their root. Eventually, we didn't made to the submission deadline. The project was dropped. But the good thing is, I personally made to the final event as visitor, in California, and witnessed the Urban challenge. Stanford team's car was the first one complete the urban drive. But Carnegie Mellon Team's car was interfered with display board, then moved to late departure, eventually, the CMU's robot had shortest time, and claimed the first place, Stanford got second place.

During the trip to California, I attended another robotic show. I met Steven Genter, the creator of Roborealm (http://www.roborealm.com/). Roborealm is an inexpensive computer vision program. At that time, the program is video only. The pipeline data processing structure made non-programmer background people (like me) life easier. Based on Core 2 Duo machine, normal webcam, and usb GPS unit, I could process the video at 10-15 fps, and send GPS log back to my web server. 
This software also controls servo board. Therefore, this is the central piece of my low budget self-driving car.

In those two DARPA Challenges, SICK long range Laser scanner dominated the sensor technology. Every team have used at least one SICK scanner. Without it, it seems mission impossible. But I want to do video camera only approach. There are few reasons:
1. Human driver don't need range finder to drive. It is vision only.
2. All kind of range finder will send sound wave or laser beam to the object, that means you are detectable by others. Passive vision will not that easy be detected.
3. Stereo vision may not be necessary. I don't have stereo vision, but I still can estimate the distance someway. So I am not the believer for LIDAR, range finder and stereo cameras. 
4. Light field camera is an interesting concept. We can adjust the focus and reconstruct the environment after the shoot. It also provides depth information. The only issue is the price tag and available camera models.  

After DARPA challenge, self-driving car seems quite for few years. But actually is not. Maybe the small player like me is waiting for off-the-shelf technology, but big player like google, Uber and Tesla made it on the road already. Early 2016, There are three robots impress me so much. Boston Dynamic show off their latest human-like robot. George Hotz show off his self-driving car. The one man show also shows the potential of small team to contribute to the community. Then the Alpha Go defeated top human go player. What a huge milestone for the AI field. After that, the resources such as libraries, openCV,  tensor flow, deep learning, neural network, latest GPU, CPU, internet training etc are exploded. The moment I am waiting for is here. The technology is ready, I can touch it. 

Now, the biggest challenge is regulatory compliance. How to ensure the public safe, for both case inside the self-driving car and outside the car. Should programmer and car manufacturer to determine the driving decision, or the car user determine it, or the cumulative driving training data determine the car driving behaviors? There are many question to come, but here, I would like to use the following case to have some lessons learned.

October 27, 2016, George Hotz received a letter from the National Highway Traffic Administration (NHTSA) within the U.S. Department of Transportation(DOT). There is a special order directed to Comma.AI. I am curious why George Hotz doesn't reply the requests and drop his project. How hard is the meet those requests? So far, I think to answer all requests by Nov 10, 2016 is difficult while he is in China at the moment. Other than that, all requests seems reasonable to me. Can our self-driving car program meet those requests. we will find out. 

1. Describe in detail how the comma one is install ed in a vehicle and provide a copy of installation instructions for the comma one.
2. Describe in detail the advanced driver assistance features of the comma one, including how those features differ from the existing features of the vehicles in which the comma one is intended to be installed.
3. Describe in detail how a vehicle driver uses the comma one and provide a copy of user instructions for the comma one. 
4. Provide a detailed description of the conditions under which you believe a vehicle equipped with comma one may operate safety. The description must include:
    a. The types of roadways on which a vehicle equipped with comma one may operate safely;
    b. The geographic area in which a vehicle equipped with comma one may operate safely;
    c. The speed range in which a vehicle equipped with comma one may operate safely;
    d. The traffic conditions in which a vehicle equipped with comma one may operate safely;
    e. The environmental conditions such weather or time of day in which a vehicle equipped with comma one may operate      safely; and 
    f. The amount and type of driver inputs necessary for a vehicle equipped with comma one may operate safely.
5. Provide a detailed description of the basis for your response to Request No.4, including a description of any testing or analysis to determine safe operating conditions for a vehicle equipped with comma one. 
6. Describe the steps you have taken or plan to take to ensure the safe operation of a vehicle equipped with comma one, including but not limited to automated shutoff comma one features and owner education.
7. Provide a list by make, model, model year or year of production of each vehicle for which you support or anticipate supporting use of the comma one. 
8. Describe in detail any steps you have taken to ensure that installation of the comma one in any supported vehicle does not have unintended consequences on the vehicle's operation. 
9. Describe the functionality of comma one, if any, if installed in an unsupported vehicle. 
10. Have you done any analysis or testing of the impact or potential impact of comma one on the vehicle's compliance with the FMVSS? If yes, please describe the analysis or testing the detail and provide supporting documentation. If no, describe why not. 
11. Describe in detail how the comma one impacts a vehicle's rear-view mirror, including whether it requires removal of the rear-view mirror or the extent to which it blocks or obstructs the rear-view mirror. 
12. State you position on how the comma one does or does not affect a vehicle's compliance with FMVSS No. 111, Rear-view mirror (49 C.F.R. & 571.111), and provide any supporting information or documentation to support your position.
13. State the date on which you currently plan to begin selling the comma one, and provide a list of all retailers and/or websites through which you anticipate selling the comma one. 
14. State the date on which you currently plan to begin shipping the comma one.
15. Provide any other information which you believe supports the safety of the comma one. 

 



     
  
  
  