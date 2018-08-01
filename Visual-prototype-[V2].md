There's two things in this article:
* [Article Flow in words](https://github.com/AliaElKattan/survivalofthefittest/wiki/Visual-prototype-%5BV1%5D#article-flow)
* [Visual manifestation of the decision-making simulations](https://github.com/AliaElKattan/survivalofthefittest/wiki/Visual-prototype-%5BV1%5D#simulation-visual-manifestation)

## Comments
[add comments here]

# Article flow 

#### 1. Intro to the hiring process, get users involved with the narrative
- perhaps the very first thing we do is ask users to express their professional interest. Perhaps we can have a dropdown with broad categories (i.e. finance, engineering, compsci) and users choose an option they identify with, and afterwards we say 'suppose you're a recruiter for an *engineering* company ...'. We could also just start with a more open ended question, like 'What company/organization would you like to work for?'. Then the users type the their answer, and then article text is revealed below, and it reads 'suppose you're a recruiter for [your answer] company'.   
I thought that would be an effectivey way to make the article relevant to users from the get-go - if you're into compsci and would like to work at a tech company, you'd be immediately drawn in and asked to step in the shoes of those who sit at the other side of the table and make decisions about your future. 

#### 2. Choose who’s gonna get invited to the interview
- we'd explain that the task will be to evaluate applicant CV's, and that your job is to decide who's going to get invited to the interview based on your conceptions of what constitutes a successful candidate.    
_I thought about two visual approaches to make users decide about CVs, I attached explanations/photos below_

#### 4. Motivate the use of algorithms in hiring 
* explain that in the future, computers will make those choices, that it's already happening now, here we can really show off our research and link to the examples of hiring algorithms already in use

#### 5. Machine learning primer
* Explain how a hiring algorithm would work in lay terms, we could also use visual aids here
 
#### 6. Users build their own hiring algorithms
* once users somewhat understand how supervised algorithms work, they are asked to construct training data for their own hiring algorithm. Basically, they're presented with statements/CVs, that they have to evaluate. This could manifest in different ways - you could agree/disagree evaluate statements about the characteristics of a good applicant, you could do comparative evaluations of CV pairs ('choose a better candidate among the two').

#### 7. Algorithm simulation
* I'm still struggling how to represent machine choices in real time. I thought the algorithm simulation would look the same as the simulation at the beginning of the article to establish a visual connection between the choices made by humans and choices made by computers. So what you'd see is a fast, animated process (e.g. you see CV's flash in front of you for a bit and than a statement signals how the machine decided'). I think it would be super useful to give users an option to stop the algorithm and examine how those choices are made. For example, you see a CV, the algorithm makes a choice, but you stop the simulation and you can see what parameters were considered in the choice, and the weight of those algorithms (e.g. reliablity: 73%, talent: 45%, education: 94%).

#### 8. Human-machine comparison + epilogue
* The last part features a comparison of the choices you made and the choices the algorithm made, ideally on same CV's. So for instance, you see two copies of Sally's CV's, which you evaluated at the beginning of the article, and under one copy you see your choice, and under the other one you see the computer's choice. You can also see the overall agreement in judgments between you and the computers. Regardless of the amount of agreement, we make a case that constructing imbuing algorithms with values is a super delicate process, during which biases can emerge, or are exacerbated, or values are misrepresented and twisted, to the detriment of those who are targeted by the algorithms.

<hr />

# Simulation: visual manifestation

I identified two approaches we could take to visualize decision-making (both human- and machine based) that goes into the hiring process.

## 1. Tinder-esque profile validation

At the beginning of the article, you're told you have to choose the right candidates for the job. You're shown applicant profiles (photo, cv, resume), and you're asked to approve or reject a candidate. So the user action is to view a profile and click a button. You're also shown the total number of candidates you have to evaluate.
![](https://github.com/AliaElKattan/survivalofthefittest/blob/master/ux-process/visual-prototypes/img/v2/cv.jpg)

## 2. Office 'game'

One way to go about visualizing decision-making would also be to make a 2D/3D office environment, which looks like this: you view the scene from behind an office desk, and there's a bunch of CV sheets lying on your desk. On one side you have a trash can, where you have to throw unsuccessful applications. On the other side you have a box where you put successful application. You can view a given CV by clicking on it, thereby bringing it into view from the pile of CV's on the desk. Then you have to drag the CV to the either side of the scene based on your decision, and the pile in front of you gets smaller. The user action is thus dragging, so the choice you make is more embodied.

* default view
![](https://github.com/AliaElKattan/survivalofthefittest/blob/master/ux-process/visual-prototypes/img/v2/desk1.jpg)

* when you click a CV from the pile on the desk, you see it from up close, so you can read the details, see the image of the applicant, decide whether you're accepting or rejecting them
![](https://github.com/AliaElKattan/survivalofthefittest/blob/master/ux-process/visual-prototypes/img/v2/desk2.jpg)

### Next Steps
For the more recent version of our visual prototype, please check our [User Experience page](https://github.com/AliaElKattan/survivalofthebestfit/wiki/User-Experience).

