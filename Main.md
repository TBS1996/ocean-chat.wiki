working name: oceanchat

# Overview

oceanchat is supposed to be an omegle-like chat application with a twist, users will be paired up with the person the closest personality type to their own, as assessed by the big 5 personality test. 
 
Here is an excellent intro to the big 5 test: https://www.youtube.com/watch?v=Pc8IDcRVPZ4  
to take the test yourself, you can use this: https://openpsychometrics.org/tests/IPIP-BFFM/

# MVP 

First we will simply focus on creating a minimum viable product. This would be a simple web page, where you can enter in your personality scores that you get from another website. You would click a button to start chatting, and after some seconds it should hopefully find another user who is close to your personality. You will receive a message saying each others scores and how you differ, and you can start chatting.

# Tech stack

The tech stack is axum for backend, and dioxus on the front-end.

dioxus has a nice getting-started guide here: https://dioxuslabs.com/learn/0.5/getting_started  

it doesnt seem like theres an official tutorial for axum, but this playlist seems good: https://www.youtube.com/watch?v=tzFdrLxv1Bg&list=PLrmY5pVcnuE-_CP7XZ_44HN-mDrLQV4nS    
 
# future plans?

* encryption
* stopping bots, captcha probably? 
* video call
* maybe a login system to prevent bad actors
* mobile support, supposedly pretty easy with dioxus
 
