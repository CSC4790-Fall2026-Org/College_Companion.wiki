# 1. Final Artifacts
## 1.1 Abstract
[Sean Gallagher, Arielle Korn, and Lily Sweeney’s College Companion abstract](https://github.com/CSC4790-Fall2026-Org/College_Companion/wiki/Project-Abstract)

## 1.2 Final Poster
[Final Poster Link](https://github.com/CSC4790-Fall2026-Org/final-presentation-2026/blob/main/poster/College_Companion_Poster.jpg)

## 1.3 Lighting Talk
[Lighting Talk Link](https://github.com/CSC4790-Fall2026-Org/final-presentation-2026/blob/main/lightning-talk/College%20Companion%20-%20Lightning%20Talk%20Final.pptx)

## 1.4 Project Management
[Github Kanban Board Link](https://github.com/orgs/CSC4790-Fall2026-Org/projects/18)

## 1.5 Final Demo Video
[College Companion Demo Video](https://drive.google.com/file/d/1muvJYTXr0LWmndOzLcXeRzkUD4o5jNHK/view?usp=sharing)


# 2. Requirements 
## 2.1 Key User Stories
| User Stories | Status |
| --- | --- |
| As a student, I want to be able to login to College Companion so that I can access the application. | Met *shallow trench |
| As a student, I want to view a dashboard when opening the application so that I can have all tasks/ideas organized in one place. | Met *shallow trench |
| As a student, I want to access a spreadsheet that keeps track of progress surrounding the application process. | Met *shallow trench |
| As a student, I want to be able to add an item to the spreadsheet so that I can keep track of other required tasks. | Met *shallow trench |
| As a student, I want to be able to remove an item from the spreadsheet so that I only am keeping track of required tasks from my schools. | Met *shallow trench |
| As a student, I want to be able to select schools to apply to so that those requirements and deadlines are visible to me on my spreadsheet | Met *shallow trench
| As a student, I want to be able to remove a School from the spreadsheet so that I only am keeping track of required tasks from the schools I am interested in | Met *shallow trench |
| As a student, I want to view progress updates throughout the application so that I can monitor my progress. | Met *shallow trench |
| As a student, I want to view a to do list with the next deadlines/due dates so that I can monitor the most pressing tasks without having to view the spreadsheet | Met *shallow trench |
| As a parent/guardian, I want to be able to login to College Companion so I can monitor my students progress. | Deferred |
| As a parent/guardian, I want to be able to view a home page so that I can see all useful information in one place  | Deferred |
| As a parent/guardian, I want to be able to view my child’s spreadsheet so that I can monitor their progress  | Deferred |

## 2.2 Requirements Analysis Artifact
[Stakeholder Interview Documentation](https://github.com/CSC4790-Fall2026-Org/College_Companion/wiki/Stakeholder-Interview)

# 3. Scope Adjustments
Overall, our scope stayed similar throughout the development process. We completed our shallow trench in a timely manner. After this completion, we choose to focus on updating our UI, AI implementation, and other smaller changes instead of expanding our scope. One change we made was shifting our focus from developing a parent view for our application. We valued completing a polished final application for students. We will plan on including a parent view if we decide to expand on the project in the future. 

# 4. Risks
[Risks Identification and Mitigation Plan](https://github.com/CSC4790-Fall2026-Org/College_Companion/wiki/Risk-identification-and-mitigation-plan)

# 5. Design
## 5.1 Design Narrative
Our technology stack included Next.js for the frontend, Clerk for login authentication, Neon for database, OpenRouter for chatbot AI API, and Figma design (DHI plugin to next.js code) for our frontend. We utilized two LLM models for our AI implementation. The first LLM, GPT-4o-mini, was used to create our chatbot. The second model we used was Claude-haiku-5.5 which allowed users to autofill deadlines based on a school name and applicant type. One important change we made during application development was shifting from Groq to OpenRouter to implement our models. When using a Groq model, we were not obtaining accurate responses from our College Companion chatbot. In response, we decided that the validity of the chatbot's responses was necessary for our application, which is what drove us to make the switch to OpenRouter. 

## 5.2 Design Diagrams
[Process and Marketecture Diagrams](https://github.com/CSC4790-Fall2026-Org/College_Companion/wiki/Design-Diagrams)

# 6. Implementation
## 6.1 Development Environment
[Tech Stack]( https://github.com/CSC4790-Fall2026-Org/College_Companion/wiki/Tech-Stack), [Repo](https://github.com/CSC4790-Fall2026-Org/College_Companion)

## 6.2 Implementation Challenges
Our largest challenges were related to AI implementation and database implementation. It was difficult to locate a low-cost LLM to be used in our application that generated responses quickly and answered questions accurately. For our database, we originally were working with Supabase but had challenges connecting it with Clerk which we were using for our login. This forced us to pivot and implement neon as our new database. Additionally, implementing the college checklist automation was a multi-step process. We had already developed the variables and methods for adding a school to the checklist prior to implementing the autofill feature using AI. Thus, to include this feature we had to completely rework the structure and functions of our existing code to account for manual and automated inputs.

## 6.3 Code Samples
[Clerk for Login](https://github.com/CSC4790-Fall2026-Org/College_Companion/compare/fdec4b4216ee892787f8344a778465b185d75a11...f04d7cb674cb68f02b7d3030e6308ab091ddaf11)
[College Checklist AI Implementation](https://github.com/CSC4790-Fall2026-Org/College_Companion/compare/0aec51c95a9a4705bc573f9ff93df9bdc57dd8b1...a96074dddabafd932f1c2f8f60c6da686c26431b)

## 6.4 User Interface
[Web Application Screenshots](https://github.com/CSC4790-Fall2026-Org/College_Companion/wiki/Release-3-Artifacts)

# 7. Testing
## 7.1 Test Scenarios 
[Testing Spreadsheet](https://github.com/CSC4790-Fall2026-Org/College_Companion/wiki/Testing-Spreadsheet)

## 7.2 Alpha Test Results
[Alpha Testing Spreadsheet](https://github.com/CSC4790-Fall2026-Org/College_Companion/wiki/Alpha-Test-Results)

## 7.3 Known Issues
[Known Defects](https://github.com/CSC4790-Fall2026-Org/College_Companion/wiki/Known-defects-(bugs))

# 8. AI Usage
[AI Usage Documented](https://github.com/CSC4790-Fall2026-Org/College_Companion/wiki/AI-Usage)

## 8.1 Project Functionality
AI was used internally within our project with the OpenRouter AI API with models such as GPT-4o-mini to provide a chatbot called college companion which answers college-related questions from users and claude-haiku-5.5 which looks at the information users have put about their colleges in the colleges tab and deadlines tab to offer them tailored advice based on their colleges and deadlines coming up. Additionally, the user can upload the name of their specific college and it generates the deadlines for that specific school. How the AI is integrated is the project is connected to OpenRouter from the [Next.js](http://next.js/) server routes to give the college chat responses, and generate application tasks based on the college for the college page. Chat prompts and the streaming responses are both handled in page.tsx lines 892 - 1043 and [route.ts](http://route.ts/) lines 184-226. Additionally, the generated application deadlines and tasks are listed as structured JSON prompts in [route.ts](http://route.ts/) in line 32 and [route.ts](http://route.ts/) line 40.

## 8.2 Software Engineering
AI was used in the construction of our project for the setup and barebones makeup of our UI. Additionally, we used it for debugging and integration of our AI API. The only model we used for development was copilot integration within Visual Studio Code. AI usage in our project helped us speed up development of certain features significantly, allowing us to test certain things quickly to see what worked. Additionally, using prompting to make small changes rather than big ones at a time allowed us to get small specific changes that kept our original vision in mind without AI making too many of the specific creative decisions for us, and allowing us to make sure every change worked and integrated with the website before moving onto a new change. AI usage only hindered progress on our project when the AI would not do exactly what we wanted it to and misunderstand a prompt, so we would have to rewrite certain prompts several times and be incredibly specific for what we wanted the AI to do to get the best results which would take a decent amount of time sometimes. In terms of “deskilling” in coding due to AI usage I would say that we did not experience much of that, but we did get more accustomed to looking over prewritten code by the AI to make sure we understood what was happening and when we had to write our own code after a while it did feel like we were a bit rusty but we would get back into the swing of things quick. In using AI to construct our project, I feel that we gained skills in prompt engineering and incorporating a workflow with AI to make it so AI gave us the best results possible without having to troubleshoot as much by being extremely specific and thoughtful in what prompts we used.


# 9. Future Plans for the Project
For our future project plans, we definitely want to deploy our website onto Vercel so people who can find use in our website can access it. We might continue it further as a hobby project if any one of us would like to do so and we give full permission to any people in our group to continue this project as they see fit. 

# 10. Sprint Retrospective
Overall, we feel that we created an application that we are very proud of. At the beginning, we simply wanted to build an application that helped others. Through this project, we were able to complete this. We developed an application that provides students with knowledge and organization to help them handle the college application process. One of our biggest takeaways from this project was the importance of communication. When developing software, it is essential to communicate changes made to the code, scope, features, and more. Our strong communication was extremely helpful when creating College Companion.

## 10.1 Reflection
Our communication and collaboration were strong throughout all of the sprints. We were able to reflect on issues or changes that needed to be made and crafted plans to make these changes. We also stayed true to our original scope. One thing we could work on is consistently pushing and pulling to the repo when making changes to code. Looking back on our 3 adjectives on MS Teams, we were able to create an application that was creative, polished, and professional. One lesson we learned was the importance of not procrastinating big features / implementations. Another thing we took away from this was how to evenly distribute work and how important time management skills are.

## 10.2 Curriculum
We think that the most useful topic or course was Software Engineering. Through this project, we utilized agile methodology, process/marketecture view diagrams, and ideas like scope / shallow trench which were all learned in the Software Engineering course. Additionally, Platform Based Computing provided us with a foundation for web and mobile application development tools which we found useful.

## 10.3 Advice
Start working on drafting clear shallow trench right away that outlines your scope for the project. Make sure to stick to your scope and shallow trench. Be sure to connect the frontend with the backend sooner rather than later. Wait to focus on UI elements until the end of the project, focusing on essential implementations and a basic UI first. Sometimes you might feel discouraged, but stick with it - you got this!






























