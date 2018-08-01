# Survival of the Best Fit: User Experience

#### Outline

1. Introduction
2. Users make hiring choices
3. Primer to machine learning and the use of algorithms in hiring
4. Users build training data for their own hiring algorithm
5. Comparison of human and machine choices
6. Conclusion

## Experience flow

### 1. Introduction
_Survival of the Best Fit_ discusses issues concerning artificial intelligence through an example of machine learning algorithms used during the hiring process. Broadly, the piece is divided into two parts. The first part exposes job hiring as an act of balanced, and often difficult, assessment and decision-making. The second part focuses on machine analogues of human decision-making and the implications of deferring human decisions to algorithms.   
Our goal in the introductory part is to underscore the impact hiring decisions have on our lives, and reveal the complexity of reasoning required to make hiring choices that commit to fairness, openness, and equal opportunity for all.   
The experience begins by asking users to express their professional interest in a dropdown form. Upon completing the form, a paragraph of text would be revealed, tailored to the users' field of interest. Later, users are asked to evaluate sample CV's that reflect their professional interest.

<p align="center">
  <img width="50%" height="auto" src="https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/Components%20-%20FirstQuestionDropdown-Expanded-LighterGrey.png">
<br />
<b> Figure 1: Professional interest form </b>
<br />
</p>

<i>At the beginning of the experience, users are asked indicate their field of professional interest in a dropdown form </i>
<br />
<br />

<p align="center">
  <img width="60%" height="auto" src="https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/Components%20-%20IntroPargraph%20-%20grey.png">
<br />
<b> Figure 2: Introductory text paragraph </b>
<br />
</p>
<i> The opening paragraph is tailored to users' preferences to make the process of hiring and the use of A.I. in hiring relatable on a personal level. </i>

<br />

### 2. Users make hiring choices
Whereas many professionals have only took part in interviews as _interviewees_, we want to expose the perspective of those who sit at the other side of the table, that is, the _interviewers_. To be able to make informed assessments of what it means to delegate human choices to algorithms, we want to make users experience the process of choosing the right candidate for hire. To that end, _Survival of the Best Fit_ puts users in a scenario in which they have to accept or reject virtual applicants' CV's based on their own notions about what constitutes a successful candidate.

<p align="center">
  <img width="50%" height="auto" src="https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/office_view/deskview1.JPG">
 <br />
<img width="50%" height="auto" src="https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/Components%20-%20OfficeSelected%20CV.png">
<br />
<b> Figure 3: Hiring simulation </b>
<br />
</p>

_Users are tasked with choosing candidates that get invited to a dummy interview. The simulation is set in an office environment, with a pile of CV's lying around on the office desk. Individual CV's come into view after the user clicks on one from the desk pile. The CV in focus can then be accepted, rejected, or the decision is held off until later time. To accept an applicant, one has to drag the selected CV to a box on the desk on the left side of the screen. To reject an applicant, the CV has to be dragged to the right side of the screen and effectively thrown in the trash bin placed next to the desk. Having to drag CV's around the screen surface between an acceptance box and a trash bin gives rise to an embodied interaction designed to underscore the significance of hiring choices and their underlying reasoning._

### 3. Primer to machine learning and the use of algorithms in hiring
After users conduct their own hiring process, the experience shifts focus to hiring choices performed by machine learning algorithms. To establish a shared terminology and conceptual understanding of the issues at stake, an introduction to machine learning and A.I. in lay terms will be included in the experience, with the help of visual aids. In addition, we will motivate the use of hiring algorithms and use it as an example to discuss issues pertaining to machine learning more broadly.

### 4. Users build training data for their own hiring algorithm
Once a conceptual framework for evaluating A.I. applications is established, users will be asked to build their own training data for a custom hiring algorithm that will later be used to pick successful candidates, just like the users did previously. The training phase will consist of statements about characteristics of successful job applicants. By indicating their dis/agreement with the statements, users will prime the hiring algorithm according to their own values and preferences.   

Upon completing the training phase, users will see a loading animation that will represent the deployment and processing of the hiring algorithm. An opaque representation of work such as a loading animation is chosen deliberately to shed light to the so-called black box problem in A.I. applications, wherein the actual algorithmic decision making is inaccessible, often even to developers themselves.

<p align="center">
  <img width="60%" height="auto" src="https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/Components%20-%20training%20data%20%E2%80%93%20grey.png">
<br />
<b> Figure 4: Choosing training data for the hiring algorithm </b>
<br />
</p>
<i> A set of statements will be used to determine the way the hiring algorithm will make its choices. By agreeing or disagreeing to the presented statements, users will be able to steer the algorithm's decision-making to their own preferences. <i/>
<br />
<br />
<br />

<p align="center">
  <img width="35%" height="auto" src="https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/Components%20-%20Progress%20Bar%20%E2%80%93%20grey.png">
<br />
<b> Figure 5: Deployment of the hiring algorithm </b>
<br />
</p>
<i> After users respond to training data statements, a loading animation will represent the algorithm's ongoing evaluation of CV's behind the scenes </i>

### 5. Comparison of human and machine choices
The main issue tackled by _Survival of the Best Fit_ is the risk that machine learning algorithms either propel existing biases of its creators, or distort the intentions of developers even if the latter are genuinely committed to fair outcomes of the applications they are building. We want to highlight this risk by putting in comparison the hiring decisions made by users and the decisions made by the machine learning algorithm. After the hiring algorithm completes the processing of CV's, users can see the overall agreement in decision-making between themselves and the algorithm. Moreover, the experience will also allow for a more granular view of the decisions made by users and the hiring algorithm on same CV's. To remove the usual cloak of secrecy surrounding the inner workings of machine learning algorithms, we will allow users to inspect individual algorithm choices. By clicking on CV's evaluated by the hiring algorithm, a list of parameters taken into account by the algorithm in its decision-making will come into view. 
Although we deliberately 'hide' the algorithm behind a loading animation earlier in the experience to introduce users with the 'black-box' problem, we ultimately believe that making the behind-the-scenes of A.I. applications more visible and accessible to a lay audience will increase users' engagement with the topic and their willingness to take actions with respect to issues related to A.I. applications in the future.

<p align="center">
  <img width="50%" height="auto" src="https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/Components%20-%20Comparison%20%E2%80%93%20grey.png">
<img width="50%" height="auto" src="https://github.com/AliaElKattan/survivalofthebestfit/blob/master/ux-process/visual-prototypes/img/v3/Components%20-%20Comparison%20%E2%80%93%20inspect%201.png">
<br />
<b> Figure 6: Comparison of hiring decisions</b>
<br />
</p>
<i> Users can compare their hiring choices to the decisions carried out by the algorithm they helped construct. In addition to viewing a global level of agreement in decision-making, users can take a closer look at the choices made by the algorithm to gain a more profound understanding of the inner workings of A.I. applications. By clicking on a CV evaluated by the hiring algorithm, one can inspect a list of parameters the algorithm took into account while making its decisions. </i>

### 6. Conclusion
After comparing their choices to those of the hiring algorithm, users will be given a summary of the issues they explored first-hand throughout the experience. In addition, the concluding part will feature a list of useful resources for further engagement with the topic at hand.