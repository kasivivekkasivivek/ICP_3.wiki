## Student and Course Details :-
**Student Name :- Kasireddy Vivek Reddy** <br>
**Student Email :- vknwh@umsystem.edu**<br>
**course Name :- Web and Mobile Application Programming ( CSEE5590/CS490 )**<br>
**Instructor Name :- Yeruva, Vijaya Kumari**<br>
**coordinator Name :- Dr. Yugyung Lee**<br>
**TA's :- Khan, Muhammad Zubair and Alanazi, Ahmed**<br>
<hr>

# ICP_3 Rock-Paper_scissors Task :- 
This is a JavaScript task where I have created a dynamic web application where the user can play the Rock-Paper-Scissors game. <br>
_**Live Demo :- <a href="https://icp3rps.ccbp.tech/" target="_blank">https://icp3rps.ccbp.tech/**_ </a><br> <br>

I would firstly like to show the output of my task then I will be giving a detailed explanation about each part of the code. <br>
**OUTPUT :-**
![Rock-paper-scissor game output](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/final%20output%201.PNG)
 <br>

### **_**STEP 1 (HTML and CSS code):-**_** <br>
 Firstly I have created the UI of the application using HTML and CSS. SO here I have create mainly 4 containers , those are header Container , Score Container , image container and finally output container.<br>
_**Header Container:-**_ Header container includes the heading for the application. The below image and the css code will explain this.
<br>
![Header Html code](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/header%20HTML%20code.PNG)
<br>
![header css code](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/header%20css%20code.PNG)
<br>
**Output of header container :-** 
<br>
![header container output](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/header%20container%20output.PNG)


_**Score Container :-**_ In score I have created 2 sub-container one for player score and the other for computer score. Here the score gets updated dynamically from the backend end using JavaScript based on user interaction with the web application. So to achieve this I have used id to link html tag and JavaScript.
![Score Container html code ](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/score%20container%20code.PNG) 
<br>
![Score container css code](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/score%20container%20css%20code.PNG)
<br>
**Output Of Score Container :-**
![score container output](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/score%20container%20output.PNG)

_**Image Container :-**_ In Image container I have created 3 sub container where each container has image and a button indicating rock/paper/scissors. 
On clicking the button indicates the user choose rock or paper or scissor. SO I have used a unique id for 3 different buttons and I linked it with JavaScript using id. Below is the HTML and CSS code explaining this concept.
![image container HTML code](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/image%20container%20code.PNG)
<br>
![image container css code](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/image%20container%20css%20code.PNG)
<br>
![Button code css](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/button%20code%20css.PNG)
<br>
**OUTPUT of Image Container :-** 
<br>
![image container output](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/image%20container%20output.PNG)
<br>

_**Output Container :-**_ 
 In the output container I have displayed mainly 2 things they are what the computer choose and what the user choose. So based on both computer choice and user choice I declare the winner. So here I have the other text element to display the game status. So the status and computer/user choice keep changing each time so I have used id and linked it with JavaScript so the web application can achieve dynamic nature. The below HTML and CSS code explains the nature of the application.
![output container html code](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/output%20container%20code.PNG)
<br>
![Output container css code](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/output%20container%20css%20code.PNG)
<br>
**Output of output container :-** <br>
![output container output](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/output%20container%20output.PNG)

## _**STEP 2 (JavaScript Code)**_:- 
**Declaring Variables :-**
 So after creating the static part of the application , I wrote JavaScript code to achieve dynamic nature to the code. So I have created a JavaScript file and linked it with HTML. So firstly I have declared all the variables in the JavaScript using the var and I have used concept of DOM (Document Object Model) to link it with HTML. The below image would show how I did it. I have even declared variables like player initial score , game status i.e which explains whether player has won or computer has won or is it a tie.
 <br>
![JavaScript variables declare ](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/disclare%20variables%20code.PNG)
<br>
**Update Score Function :-** 
So Initially when the application is started the score should be 0 and based on user interaction the score should keep changing.so I wrote a function to update the score. Below image would explain this concept .
<br>
![Update score code](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/update%20score%20code.PNG)
<br>

**Display Text function :-** Since this is a dynamic web application the text content on the page should constantly keep changing based on the user interaction. So I have created a display Text function where I wrote the code on how to display the text. So here in this cases based on user button click the text keep changing.
<br>
![display text function code](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/display%20text%20code.PNG)
 
_**Onclick function for Rock, paper , Scissor :-**_ 
SO here is the major part of the application where I wrote a code for each onclick event of the button i.e for rock button , paper button and Scissors button. So I have used numbers for each rock ,paper and scissors and based on the number matching I have wrote the entire function for each click event. So to achieve this I have used math random function and below images would demonstrate this.
<br>
**Onclick Rock Button :- (onClick event)** <br>
![onclick rock button code](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/onClick%20rock%20button%20code.PNG)
<br>
**Onclick PaperButton :- (onClick event)** <br>
![onclick paper button](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/onClick%20paper%20button%20code.PNG)
<br>
**Onclick Scissors Button :- (onClick event)**
<br>
![onclick scissors button](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/onClick%20scessiors%20button%20code.PNG)
<br>

### _**STEP 3 :- (Output of the Application )**_

Here are the outputs of the application based on various scenarios i.e a cases when player wins or a case when computer wins and a case when it is a tie. We can also observe the score getting changed each time based on game status i.e won/lose.
<br>
**Player Won :-**
<br>
![player won image](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/player%20won.png) 
<br>

**Computer Won :-**
<br>
![Computer won ](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/computer%20won%20edited%20-%20Copy.png)
<br>

**Tie :-**
<br>
![game tie image](https://github.com/kasivivekkasivivek/ICP_3/blob/main/rock-paper-sessior/images/game%20tie.png)

**You Check the live demo of the application here :- https://icp3rps.ccbp.tech/**


