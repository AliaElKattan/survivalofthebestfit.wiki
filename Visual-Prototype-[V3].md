# Survival of the Best Fit: User Experience
_Survival of the Best Fit_ is structured as a web simulation accompanied with explanatory text. *[more here]*



## Experience outline

1. [Introduction](https://github.com/AliaElKattan/survivalofthebestfit/wiki/Visual-Prototype-%5BV3%5D#introduction)

2. [Users make hiring choices](https://github.com/AliaElKattan/survivalofthebestfit/wiki/Visual-Prototype-%5BV3%5D#users-make-hiring-choices)

3. [Primer to machine learning and the use of algorithms in hiring](https://github.com/AliaElKattan/survivalofthebestfit/wiki/Visual-Prototype-%5BV3%5D#primer-to-machine-learning-and-the-use-of-algorithms-in-hiring)

4. [Users build training data for their own hiring algorithm](https://github.com/AliaElKattan/survivalofthebestfit/wiki/Visual-Prototype-%5BV3%5D#users-build-training-data-for-their-own-hiring-algorithm)

5. [Comparison of human and machine choices](https://github.com/AliaElKattan/survivalofthebestfit/wiki/Visual-Prototype-%5BV3%5D#comparison-of-human-and-machine-choices)

6. [Conclusion](https://github.com/AliaElKattan/survivalofthebestfit/wiki/Visual-Prototype-%5BV3%5D#conclusion)

<hr />

## Experience flow

### 1. Introduction
Survival of the Best Fit discusses issues concerning artificial intelligence through an example of machine learning algorithms used during the hiring process. Broadly, the simulation is divided into two parts. The first part exposes job hiring as an act of balanced, and often quite difficult, assessment and decision-making. The second part focuses on machine analogues of human decision-making and the implications of deferring human decisions to algorithms.   
Our goal in the introductory part is to underscore the impact hiring decisions have on our lives, and reveal the complexity of decision-making required to make hiring choices that commit to fairness, openness, and equal opportunity for all.   

The piece would begin by asking users to express their professional interest in a dropdown form. Upon completing the form a paragraph of text would be revealed, tailored to the users' field of interest. Later, users are asked to evaluate sample CV's that also reflect their professional interest.

![Introduction -  Dropdown Form](https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/Components%20-%20FirstQuestionDropdown-Expanded.png) .  
_Users are asked indicate their professional interest_

![Introduction - opening paragraph](https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/Intro-text.png) .  
_The opening paragraph is tailored to users' preferences._

### 2. Users make hiring choices
Whereas many professionals have only took part in interviews as _interviewees_, we want to expose the perspective of those who sit at the other side of the table, that is, the interviewers. To be able to make informed assessments of what it means to relegate parts of human choices to algorithms, we want to make users experience the process of choosing the right candidate for hire. To that end, _Survival of the Best Fit_ presents users with a task to evaluate virtual applicants' CV's and decide who will be invited to the interview, based on the users' own notions about what constitutes a successful candidate.

![Hiring process simulation](https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/office_view/deskview1.JPG)
_Users are tasked with choosing candidates that get invited to an interview. The simulation is set in an office environment, with a pile of CV's scrambled on the office desk. Individual CV's come into view after the user chooses one from the desk pile. Users can either accept the applicant's CV, reject it, or hold off their decision until later. To accept an applicant, one has to drag the selected CV to a box on the desk in the left part of the screen. To reject the applicant, the CV has to be dragged to the right side of the screen, landing in the trash bin placed next to the desk. Having to drag CV's around the screen surface between and acceptance box and a trash give rise to an embodied interaction designed to emphasize the impact of hiring choices and their underlying reasoning._

### 3. Primer to machine learning and the use of algorithms in hiring
After having users conduct the hiring process, the experience shifts focus to hiring choices performed by machine learning algorithms. To establish a shared terminology and conceptual understanding of the issues at stake, an introduction to machine learning and A.I. in lay terms will be included in the experience, with the help of visual aids. In addition, we will motivate the use of hiring algorithms as an example to discuss issues pertaining to machine learning more broadly.

### 4. Users build training data for their own hiring algorithm
Once a conceptual framework for evaluating the virtues and downsides of A.I. applications is established, users will be asked to build their own training data for a custom hiring algorithm that will later be used to pick successful candidates, just like the users did previously. The training phase will consist of statements about the characteristics of successful candidates. By indicating the degree of their dis/agreement with the statements, users will prime the hiring algorithm according to their own values and preferences.   

Upon completing the training phase, user will see a loading animation that will represent the working of the hiring algorithm. An opaque representation of work such as a loading animation is chosen deliberately to allude to the so-called black box problem in A.I. applications, wherein the actual algorithmic decision making is hidden from the developers themselves.

![Training phase sample statement](https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/TrainingPhase.png) .  
_A set of statements will be used to determine the way the hiring algorithm will make its choices. By agreeing or disagreeing to the presented statements, users will be able to steer the algorithm's decision-making to their own preferences._

![Loading animation will represent the working of the hiring algorithm](https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/Components%20-%20Progress%20Bar.png)
_After users respond to training data statements, a loading animation will represent the ongoing CV's processing performed by the hiring algorithm_

### 5. Comparison of human and machine choices
The main issue discussed by _Survival of the Best Fit_ is the risk that machine learning algorithms either propel existing biases of its creators, or distort the intentions of developers even if the latter are genuinely committed to fair outcomes of the applications they are building. We want to highlight this risk by comparing the choices conducted by the users with the choices performed by the hiring algorithm. After the hiring algorithm is done processing applicant's CV's, users can see the overall agreement in decision-making, as well as a more granular view of the decisions made by users and the algorithm they primed. To remove the usual cloak of secrecy surrounding the inner workings of machine learning algorithms, we will allow the users to inspect individual algorithm choices. Upon clicking on the CV's assessed by the hiring algorithm, a list of weighted parameters taken into account by the algorithm will come into view. 
Whereas we deliberately 'hide' the algorithm behind a loading animation earlier in the experience to shed light to the 'black-box' problem, we ultimately believe that making the behind-the-scenes of A.I. applications more visible and accessible to a lay audience will increase the users' engagement with the topic and their willingness to take actions with respect to issues related to A.I. applications in the future.

![Decision-making comparison between users and the algorithms they helped construct](https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/Components%20-%20ChoiceComparison.png)



### 6. Conclusion
After comparing their choices to those of the hiring algorithm, users will be given a summary of the issues they explored first-hand by means of a series interactions throughout the experience. In addition, the concluding part will feature a list of useful resources for further engagement with the topic at hand