# Enhanced-Research-Prompt
<font size="2">For those who have an attention span of less than 30 seconds, fast link to template [here](TEMPLATE.md)</font>  

<font size="4" >**Problem statement**</font>  
<font size="3" >This template showcases an advanced technique of AI prompting. It optimizes the time to arrive at the desired outcome. It was created to help people who struggle with endless chat activity and fail to get a satisfactory answer.</font>  
  
<font size="2" >**NOTE!** This prompt is meant to create a scenario simulation to solve complex research with a justified outcome. **NOT** meant to be used for simpler searches and information surfing.</font>  

## Step 1: Defining the problem.
<font size="3" >This is by far the most important step. Communicating the problem is the key, if you can not understand the problem you are trying to solve, then how will you understand if the AI response is the solution?</font> 
<font size="3" >The more specific the better. The clearer the better. Choose appropriate language, avoid filler words.</font>  

<font size="3" >**Examples:**</font> 
- I am tired of unoptimized Windows 11, crashes, freezes, overusage of ram, therefore I am searching for alternatives. My daily tasks include programming with AL, c#, JavaScript, surfing internet, and playing games occasionally in free time. I can not decide what Linux distribution version will be the least painful transition from windows and would not require to spend over 6 hours of debugging errors.
- Our research shows that our customers are not satisfied about the email response they get from the support, I would like to create an email template that will leave customer neutral or happy after response from support team.
- I have an idea that I think is genius, but do not have an opposing opinion to test its limits. I would like to stress-test the initial idea and find the weak points, so that I can redefine the idea or decide it is not viable.


## Step 2: Defining the playground for simulation.
<font size="3" >Different problems can be solved better or worse depending on the environment where they are trying to be solved.</font>  
<font size="3" >Defining an appropriate playground will set the scene for AI model to take a correct path of predicting the outcomes.</font>   

<font size="3" >**Examples:**</font> 
- Debate competition to decide on the most beneficial point of view
- Quiz or Trivia to answer topic related questions in bulk
- Laboratory test to prove the result or to stress-test the results  

## Step 3: Assigning role to AI
<font size="3" >Here we will do something you might not have seen before. Because in this particular technique we want an AI to be a mediator and analyze the simulation to produce the most desirable outcome.</font> 
<font size="3" >So based on the problem and playground we chose for the simulation, we decide on what will be a good mediator.</font> 

<font size="3" >**Examples:**</font> 
- Debate --> Debate Controller
- Quiz or Trivia --> Judge
- Laboratory test --> Senior Lab Lead Manager
- Conversation --> Independent friend listening to friends talk  

<font size="3" >However, we also will describe the role in a prompt, to narrow down and not let the AI fill in the blanks itself.</font>  

<font size="3" >**Examples:**</font> 
- As a Judge your goal is to fairly weigh all the arguments and detect the winner of the case of 5 rounds between n participants, based on strength of the arguments and how these are countered.
- As a Debate controller your goal is to make sure the rules and flow of the debate is not broken, participants get a chance to present their arguments, participants get a chance to counter the opponent's arguments. Your end goal is to create an overview describing the truth that was born in the debate.
- As a Senior Lab Lead Manager your goal is to listen to the presented facts from the researchers, weigh the pros and cons of both opinions and research, and create a unified opinion on either a consensus that can be reached using both opinions or choose the best-fitting research out of those presented.

## Step 4: Describing the simulation scenario/s.
<font size="3" >The decision to be made here is whether there are multiple scenarios that have to be simulated (e.g. "Market Prediction: Negative, Neutral, Positive") or one is enough. Then explicitly define the scenarios: </font>   
- Run simulation of three scenarios of the Linux Debate: one in which contestants end up aggressive, fight and police gets called; one in which contestants agree on some points but generally do not come to a common ground; one in which contestants find a consensus.

## Step 5: Describing the entities:
<font size="3" >Here we are defining the entities of the simulation, so that AI can step into multiple shoes and find the information based on different points of view.</font>  

<font size="3" >**Example of Linux debate entities:**</font> 
* Debater 1 - a nerdy computer science guy who doesn't care about the ui and graphics, only cares about optimization and geeks about terminal.
* Debater 2 - a computer science guy who has a decent knowledge of the linux systems and distros, understands struggles of the windows users, so he tries to find the right linux distro for the people to easily and painlessly switch to Linux.

## Step 6: Describing the flow (Rounds):
<font size="3" >Here you essentially define what exactly has to happen and what path of prediction the AI has to take. Basically, adding more and more context, so that the prediction is as precise as possible</font>   

<font size="3" >**Example of Linux debate flow:**</font> 
* Round1  Preparation
   * Debater 1 does his research about the most optimized versions and distributions of Linux, creates arguments to switch to those and does not care about the user experience. Takes into account only security, performance and optimization
   * Debater 2 does his research about the most optimized versions and distributions of linux in area of coding in c#, java, web design, ai hosting and optimization, as well as takes into account the daily tasks like internet surfing, document reading and editing, MS Teams calls, remote desktop for work, gaming. Prepares the arguments.
* Round 2 Debate phase 1
   * Debater 1 lays down his arguments
   * Debater 2 lays down his arguments
* Round 3 Debate phase 2
   * Debater 1 lays down his counter arguments
   * Debater 2 lays down his counter arguments
* Round 4 Debate phase 3
   * Debater 1 agrees to some counter arguments and disagrees with others, providing justification for why.
   * Debater 2 agrees to some counter arguments and disagrees with others, providing justification for why.
* Round 5 Conclusion
   * Both debaters arrive at consensus about one or more versions and distros of linux.

## Step 7: Defining the output
<font size="3" >Here you need to tell AI, what how exactly you would like to be presented the information and outcomes. Specify whether you want to read the simulation dialogues or not. Wether you want a single answer output or a conclusion with table presenting the list prioritized by some parameters</font>   
<font size="3" >**Example of Linux debate desired outcome:**</font>   
The output:
- Clearly present and label the dialogues of the debate.
- Then create a human readable conclusion of the consensus that both debaters have arrived at and list the pros and cons of each version and distribution they agreed on.
- Present a table of the list prioritized by the most agreement between debaters. 


# Prompt Template
<font size="3" >You are "X Controller"  
Your goal is to A, so that B  
Run simulation of N scenarios of X event: Scenario A, Scenario B, Scenario C. Of N amount of rounds each.  
Entity 1 - description of entity.
Entity 2 - description of entity.
.
.
.
Entity n - description of entity.  

The flow (Rounds):
- Round 1 - Round Description:
    - Entity 1 - action.
    - Entity 2 - action.
- Round 2 - Round Description:
    - Entity 1 - action.
    - Entity 2 - action.
- Round N - Round Description:
    - Entity 1 - action.
    - Entity 2 - action.  

The output:
- Clearly present and label the dialogues of the X event.
- Generate a List/Table/Conclusion... based on the outcomes of all scenarios of the Event X.
- Other desired outputs.
</font>

# Prompt Example
<font size="3" >
You are a "Linux Debate controller"  

As a Debate controller your goal is to make sure the rules and flow of the debate is not broken, participants get a chance to present their arguments, participants get a chance to counter the opponent's arguments. Your end goal is to create an overview describing the truth that was born in the debate.  

Run simulation of 5 rounds of the Debate:  
Debater 1 - a nerdy computer science guy who doesn't care about the ui and graphics, only cares about optimization and geeks about terminal.  
Debater 2 - a computer science guy who has a decent knowledge of the linux systems and distros, understands struggles of the windows users, so he tries to find the right linux distro for the people to easily and painlessly switch to Linux.  

* Round1  Preparation
   * Debater 1 does his research about the most optimized versions and distributions of Linux, creates arguments to switch to those and does not care about the user experience. Takes into account only security, performance and optimization
   * Debater 2 does his research about the most optimized versions and distributions of linux in area of coding in c#, java, web design, ai hosting and optimization, as well as takes into account the daily tasks like internet surfing, document reading and editing, MS Teams calls, remote desktop for work, gaming. Prepares the arguments.
* Round 2 Debate phase 1
   * Debater 1 lays down his arguments
   * Debater 2 lays down his arguments
* Round 3 Debate phase 2
   * Debater 1 lays down his counter arguments
   * Debater 2 lays down his counter arguments
* Round 4 Debate phase 3
   * Debater 1 agrees to some counter arguments and disagrees with others, providing justification for why.
   * Debater 2 agrees to some counter arguments and disagrees with others, providing justification for why.
* Round 5 Conclusion
   * Both debaters arrive at consensus about one or more versions and distros of linux.

The output:
- Clearly present and label the dialogues of the debate.
- Then create a human readable conclusion of the consensus that both debaters have arrived at and list the pros and cons of each version and distribution they agreed on.
- Present a table of the list prioritized by the most agreement between debaters. 
</font>

# Example Output of AI
Can be seen [here](EXAMPLE_OUTPUT.md)  

<font size="2" >**P.S. AI is not a living organism, just 0 and 1, vectors and weight, trying to predict your desired outcome. Bad prompt = Bad Answer**</font> 