Welcome to the quiz-bot wiki!

This is a simple quiz-bot, implemented using webex SDK. Even though the application is simple, the architecture helps a great deal in understanding the Networking in the cloud Infrastructure. 

Application has two important aspects - a Load Balancer and worker container. 
When the application is deployed, a container named 'welcome-bot' is spawned up, which takes care of load balancing. Subsequently, for every new user who messages the bot, a new container is spinned up to cater that user. Each of these worker containers only live till the chat persists and are teared down. 

Project History 
1. Standalone flask based python script hosted on AWS - terrible in terms of scaling and maintainance
2. Containerising the solution - helps with migration / update. Still not good for scaling
3. Load Balancer spinning containers dynamicalyy per user - bit of an overkill but helps mimics real world scenario. 
4. Cleaning of the Application 
   - Code refactoring
   - Adding logging
   - Automate deployment / upgrade
5. Add kubernetes to imporve scaling and orchestration. 
