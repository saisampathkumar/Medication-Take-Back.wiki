<!DOCTYPE html>
<body>
<h2 align="center"> MEDICATION TAKEBACK CATALOGING APP</h2>
<h4><b>Professor:</b> Yug Yung Lee</h4>

<h4>Team Details - Team Id: 1</h4>
<blockquote>
 <p><strong>Name: </strong>Veeresha M Thotigar</p>
<p><strong>Class Id: </strong>53</p>
 </blockquote>
<blockquote>
 <p><strong>Name: </strong>Sai Sampath Kumar Raigiri </p>
<p><strong>Class Id: </strong>41</p>
 </blockquote>

<blockquote>
 <p><strong>Name: </strong> Vineetha Gummadi</p>
<p><strong>Class Id: </strong>15</p>
 </blockquote>
<blockquote>
 <p><strong>Name: </strong>Vidyullatha Lakshmi Kaza </p>
<p><strong>Class Id: </strong>26</p>
 </blockquote>

## Introduction: 

   Unused home medications serve as a source for poisonings, abuse, and misuse. Leftover medications include two primary categories: over-the-counter and prescription products, with prescription further classified as non-controlled or controlled substances.

   Managing unused, unwanted and expired medications is a safety as well as an environmental concern. Safety and accidental poisoning concerns for smaller children and family pets are on the rise, however, headlines across the nation are focusing on two distinct areas of concern: the contamination of drinking water supplies with pharmaceuticals, and the rise of teen abuse of prescription medications. 

   Traditionally, we were told to flush unwanted medications down the drain or toilet rather than keeping them in the home. Although effective in preventing medication flushing creates a new and growing problem in the environment. Antibiotics and other medications in a septic system can destroy beneficial bacteria necessary for the system to operate. Wastewater treatment plants are not designed to remove or process many compounds found in medications that end up being discharged into our surface and groundwater. 

   Community Members, especially parents of teenagers, need a safe and consistent means of disposing of unwanted medications. According to the Monitoring, the Future Survey conducted by the National Institute on Drug Abuse (NIDA), most of the teens reporting the use of medications say that they obtained them from friends or family members, with one-fifth to one-quarter reporting taking them without permission. Parents and caregivers need to understand the importance of safeguarding and proper disposal of their medications. 

   Here comes our idea “Medication take back events” collect medications from individuals and households. National attention is growing and more appropriate methods of safely disposing of unwanted medications are in the works.

## Project Goal:

The motivation of our project is to educate the community and bring awareness to the following issues regarding disposal of unused, unwanted and expired medications from the home and dispose of them safely to prevent poisonings, prevent prescription drug abuse, and protect the environment.

## Project Objectives:
1.  Illustrate the degree to which controlled prescription medications remain unused.

2.  Identify specific classes/agents that are more likely to remain unused.

3.  The objective of the system is to record all the features/details of the medications quantity prescribed and quantity remaining at the take-back events and generates the reports for public awareness and research motive.

4.  Provide recommendations for reducing the accumulation of medications in homes.
 

## Features:

  Our Medication take-back application can be accessible by all the authorized members. The system will have the features like,

1. Built using an IONIC platform.

2. Can be used on iPhone and Android mobile phones.

3. Tested on Android and IOS platform.

4. Scan the medicine using a camera.

5. Report generation.

6. The generated data will be auto-filled.

7. Generated Data will be saved in the database

8. Gathering the details of the medication.

9. Generation of the report on daily, weekly, monthly ranges and based on the event place.

## Significance:

1. To bring awareness among people of safe disposal of unwanted medications. 

2. Teen abuse of prescription medications.

3. Safety and accidental poisoning of children and family pets.

4. Keeping our environment clean of toxins from medications. 

## Screens:
<h5> For Increment - 1  we have developed the following pages:</h5>

1. Login Page

2. Registration Page

3. Contact Us 

4. About Us 
Note: Development is in progress for Contact Page & About Page

## Existing services and Widgets:

**1. RX Image API Services:**

The API request has the form:
http://rximage.nlm.nih.gov/api/{apiName}/{apiVersion}/{resourcePath}?{parameters}<br/>
Below is the link for more information.
<a href="https://lhncbc.nlm.nih.gov/rximage-api"> https://lhncbc.nlm.nih.gov/rximage-api</a>

**2. ID My Pill API Services:**

<a href="http://www.idmypill.com/blog/>http://www.idmypill.com/blog/">http://www.idmypill.com/blog/>http://www.idmypill.com/blog/</a>

**3. CAMERA:**

We use Camera to take pictures of the pill so that we can get the details of the pill using REST services.
<h2>Detail Design of Features (using tools):</h2>
<h3>WireFrames and Mockups: </h3>
<h4>Login Page</h4>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/Login%20Page(wire%20frame).png" width="450px" height="500px"><br/>
<h4>Registration Page</h4>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/Registration%20Page(wire%20frame).png" width="450px" height="500px">
<h4>Home Page</h4>

<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/Main%20Page%20(wire%20frame).png" width="450px" height="500px">
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/MEDICINE%20DETAILS%20FIRST%20PAGE(wire%20frame).png" width="450px" height="500px">
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/MEDICINE%20DETAILS%20SECOND%20PAGE(wire%20frame)%20.png" width="450px" height="500px"/>
<h3>After capturing the picture. All the required details about the medicine will be autofilled from REST services. </h3>

<h3>Architecture diagram/Sequence diagram/Class diagram </h3>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/Class%20Diagram%20.png" >

<h3>Write User Stories /Use Case/Service description </h3>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/USE%20CASE%20DIAGRAMS.png" >

<h2>Implementation (using Android/Angular.js/Bootstrap)</h2>

<h3>login.html</h3>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/Increment%201_code_snippets/login_html1.png">
<h3>login.ts</h3>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/Increment%201_code_snippets/login_html.png" >
<h3>Register.html</h3>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/Increment%201_code_snippets/register_html.png"/>

<h3>Register.ts</h3>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/Increment%201_code_snippets/register_ts.png"/>

<h3>Home.html</h3>
<p>Home page is generated with Home Page, About Page, Contacts Page using <strong>ionic g page login --tabs</strong></p>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/Increment%201_code_snippets/home_html.png"/>

<h3>Home.ts</h3>
<p>Implemented the Camera feature </p>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/Increment%201_code_snippets/home_capture.png"/>

<h2>Deployment </h2>
<p>Deployed the ionic application in <b>Web and Android </b></p>
<p>Commands to Deploy in mobile: </p>
<p><b>>> ionic cordova platform add android </b></p>
<p><b>>> ionic cordova build android </b></p>

<p>Commands to Deploy in web: </p>
<p><b>>> ionic serve</b></p>
<h6>Sreenshots after deploying in Android Mobile</h6>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/LOGIN%20PAGE%20(MOBILE%20SCREENSHOT).png" width="450px" height="500px">
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/REGISTRATION%20PAGE%20(MOBILE%20SCREENSHOT).png" width="450px" height="500px">
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/home.jpg" width="450px" height="500px">
<p>Pushed the Source code to GitHub and included the Wiki URL to the report</p>
<h2>Project Management: describe it in terms of the first increment (with ZenHub):</h2>
<h3>Implementation status report </h3>
<h3>Work completed</h3>
<p>Create Issues/tasks for Increment 1:</p>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/ZenHub/closedIssues.JPG">
<p>Burndown chart for Increment 1:</p>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/ZenHub/increment1.JPG">
<h3>Work to be completed</h3>
<h4>Increment 2 Issues</h4>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/ZenHub/increment2_issues.JPG">
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/ZenHub/increment2.JPG">
<h4>Increment 3 Issues</h4>
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/ZenHub/increment3_issues.JPG">
<img src="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/blob/master/Documentation/INCREMENT%201/ZenHub/increment3.JPG">

<h4>Bibliography</h4>
<ul><li><a href="https://ionicframework.com/docs/native/camera/">https://ionicframework.com/docs/native/camera/</a></li><br/>
<li><a href="https://ionicframework.com/docs/intro/tutorial/">https://ionicframework.com/docs/intro/tutorial/</a></li>
<p>Source Code link:</p><li><a href="https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/tree/master/src/client/src/pages">https://github.com/saisampathkumar/CS5551_WebKrakers_ProjectTeam1/tree/master/src/client/src/pages</a></li></ul>
</body>
</html>

