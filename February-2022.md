## 9 Feb 2022
### Aim: 
Familiarise with Twitter bot types, functionalities and implementations
### Notes: 
* Check out youtube tutorials to learn how most twitter bots are built   
* Most popular languages used are javascript and python    
* Twitter api such as tweepy for python and twit for js to connect bot to twitter profile to execute commands like retweet, fav and tweet    
* All tutorials create bots that run in the background when source code is executed on terminal, none have web page interface    
### Tasks: 
* Studying twitter bot built by Stefan by going through the source code available on his [GitHub](https://github.com/smarr/conf-twitter-bot) to get a better idea on how to proceed with the development    
* Doing more research on the libraries and techs used by Stefan, mainly NodeJS, TypeScript, JQuery and npm     
* Did some reading for research papers found on Google scholar relating to twitter bots.     
### Results:
* Most papers focus on building tools and algorithms to identify bots, mainly criticising bots’ notorious behaviours such as scamming and spreading fake news    
* Several papers focus on examining behaviour of bots vs humans – distinctions and similarities on usage of twitter accounts mainly based on reactions and creations of retweets, favs, tweets     
* NodeJS – provides a server environment to run javascript on server side. In COMP8870, the server used is uni’s raptor server. 
* Typescript – augmented JS, OOP, basically JS with types 
* Npm – package manager, running on terminal downloads project package and dependencies 
* jQuery – JS library that simplifies client-side HTML scripting

## 16 Feb 2022
### Aim: 
Brainstorm Twitter bot project idea and shortlist potential research papers for critical review    
### Notes: 
Shortlisted papers     
* [A large-scale behavioural analysis of bots and humans on twitter](https://dl.acm.org/doi/abs/10.1145/3298789)    
* [Reverse engineering the behaviour of twitter bots](https://ieeexplore.ieee.org/abstract/document/8554675)
* [Of bots and humans (on twitter)](https://dl.acm.org/doi/abs/10.1145/3110025.3110090)
* [Who is tweeting on twitter: human, bot or cyborg?](https://dl.acm.org/doi/abs/10.1145/1920261.1920265)      
  
Project ideas     
* Recipe bot – randomly fetches a recipe from an API, compose tweet with image, and schedule tweet to be posted on a suitable time of the day    
* Book bot – takes daily trending words and recommend reading materials that contain the words in the title     
### Tasks: 
* Doing research on existing bots on twitter and bots specifically built for educational purpose     
* Look into brainstormed ideas’ pre-existing bots     
* Shortlist potential research papers related to project idea     
### Results: 
* All researched bots on twitter are automated using codes on terminal, no web page interface      
* Searches on google about twitter bot creation returns tutorials on building bots that run on terminal only, no web page interface as well      
* Unique [recipe bot](https://twitter.com/KrogerChefbot/with_replies?lang=en) allows twitter users to mention the bot profile with ingredients and bot will reply to the @mention with recipes that contain those ingredients      
### Book bots: 
* [book chatter bot](https://twitter.com/bookschatterbot), curates book recommendations from twitter feeds     
* [the reading bot](https://twitter.com/TheReadingBot), retweet and follow when people talk about reading and books      
* [next book](https://twitter.com/nextbookbot), tweet name of book and get book recommendation for next read     
* No bots found for book recommendation that allows user to control via web page interface     
### Final idea:
* Want to create a twitter bot that can be controlled on a web page to automate tweet drafts from book API links. Tweet drafts should create a summarised tweet about the book details and also generate an image.      
* Web page to be split into two columns, one is the automated tweet creator and scheduler, another is hashtag search to allow users to view and interact with popular/latest tweets     

<img width="374" alt="Screenshot 2022-09-04 at 7 08 32 PM" src="https://user-images.githubusercontent.com/89115854/188327556-ae3de38b-cf6b-4d7d-8c6c-b99c7899cfb0.png">

