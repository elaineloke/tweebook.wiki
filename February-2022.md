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

## 17 Feb 2022
### Aim: 
Finalise critical review paper with Stefan      
### Notes: 
Planned meeting with Stefan     

### Tasks: 
* Discuss with Stefan my direction for the project      
* Consider engineering aspect which focuses on learning and utilising programming skills to build twitter bot      
* Consider research-based approach related to twitter bots, does not utilise programming skills       
* Discussion with Stefan about potential papers for critical review      

Useful questions posted by Stefan to facilitate in choosing a suitable paper:    
* What are you hoping to find out from your project?      
* What theoretical issues or perspectives does your project aim to address?     
* What research gap have you identified?     
* How does the chosen paper relate to your project? Can it be included in the final dissertation literature review?       
* Presented potential papers and discussed each paper’s summary – main focus on Gilani et. al’s “A large-scale behavioural analysis of bots and humans on twitter”     

### Results: 
* Confirm project direction will focus on engineering aspect of building a twitter bot for books recommendation, utilising Stefan’s prototype as a reference on how the twitter bot automates tweet drafts creation, with additional hashtag search that allows users to view and interact with tweets on bot’s web page         
* Chosen paper for critical review – “A large-scale behavioural analysis of bots and humans on twitter” – agreed and approved by Stefan       
* Critical review paper focuses on the analysis of bots vs humans behaviour, methodology include using a range of attributes across popularity-based partitioned dataset based on profile’s number of followers. Also performs methodical comparison that provides insight into bots and humans interactions      

## 23 Feb 2022
### Aim: 
complete first draft for critical review and conduct more research to support critiques and synthesis     
### Notes: 
Main critiques          
* Number of accounts used due not substantial due to lack of powerful tool to identify activity of Twitter profiles (bots or humans)      
* Smallest popularity group starts with 900 followers and more      
* No classifications of bots nature – good or bad motives      
 
Synthesis      
* Segregate good bots vs spambots to conduct more accurate analysis       
* Perform comparison analysis between human-controlled bots vs. automated bots       

### Tasks: 
* Read research papers that focus on specific identified critiques and synthesis to support arguments       
* Conduct external research beyond journals and scholarly papers as supporting evidence     

### Results: 
* [“Who is tweeting on Twitter: human, bot or cyborg?” ](https://dl.acm.org/doi/abs/10.1145/1920261.1920265)uses depth-first search-based crawling method to collect active twitter profiles – can be applied to Gilani et.al.’s research to collect more active users (bots and humans) for analysis       
* Sysomos [“An in-depth look inside Twitter” ](https://web.archive.org/web/20150418193013/http://sysomos.com/uploads/Inside-%20Twitter-BySysomos.pdf)revealed that 93.6% of twitter users have less than 100 followers, proving that Gilani et.al’s research that starts with dataset of minimum of 900 followers excludes a huge majority of twitter users         
* [“Behaviour enhanced deep model”](https://dl.acm.org/doi/10.1109/ISI.2017.8004887) by Cai, C. et.al. can be used besides BotOrNot and Debot to identify nature of twitter nature        
