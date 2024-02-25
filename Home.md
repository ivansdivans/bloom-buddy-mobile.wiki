Welcome to the bloom-buddy-mobile wiki!

For now this page will serve as a single place for all notes. Later notes should be either converted into issues (to be used on kanban board) or converted into Readme file section (for useful information about app usability and maintenance).

Write notes below this line

***


Ideas
Idea 1 - Buys from local farmers (7)
Mobile app for local farmers to sell their goods and people order a delivery of fresh farmer goods. 
More thoughts: Platform connect, farmers upload their available products, vegetables, fruits, meat, dairy products. Add delivery services or pick up locations. Key aspect, farmers should make pictures when uploading a new position - should create natural competition who has better features has more clients. Delivery can be done by big existing companies, Albert and Picnic. Opportunity to sell this business to them.
Can also be solution for selling vegetables or fruits, which don’t meet big supermarket standards (“ugly” veggies).

Idea 2 - Automated house plant maintenance (10)
More thoughts: Collect data from sensors like temperature, humidity, soil moisture, light. Add smart device that can be triggered to water plants or turn on the artificial daylight lamp. Send notifications about manual maintenance, for example, flies detected, too humid environment, too dark environment. Potentially can be sold to greenhouses as an interface for monitoring.
https://www.techpunt.nl/nl/xiaomi-mi-flower-care-plant-sensor.html

Idea 3 - Create your greenhouse
Mobile app that can scan your space and offer the most efficient greenhouse, vertical farm.

Idea 4 - Wine authenticity (1)
Blockchain product to verify authenticity of products like wine. Got inspired by this article https://www.linkedin.com/pulse/ai-revolution-wine-fraud-detection-bernard-marr-tgq5e/

Idea 5 - Home/house construction planner app (4)
Mobile application to plan multiple appointments with contractors -> user enters availability of planned job and whether or not it blocks other jobs and the most efficient planning is generated. Contractors could upload availability of their workers via API calls or via app (for other users). Got the idea from Jules' recent planning struggles, it seems to be a very common problem.

Idea 6 - Intelligent (electrical) wiring app (2)
No one likes cable management, and it often gets rushed in construction. We can make an app where you take a picture and drag and drop outlets or sockets and pre-existing wiring, and it generates the most efficient wiring setup for the requirements. Could also adapt this to work with other interfaces such as building computers or doing DIY electronics projects.

Other notes
- AI APIs --> Both Azure and AWS have pre-trained model APIs available that are ready to use. There are ready-to-use pre-trained and trainable models available for multiple programming languages (but they're often best used in or aimed at Python) like TensorFlow (https://www.tensorflow.org/) and PyTorch (https://pytorch.org/). 
- Idea: we could implement a simplistic microservices architecture for backend (extremely popular architecture for web application backends: https://microservices.io/patterns/microservices.html). OpenAI (company that made and owns ChatGPT) has an API. 
- For future pet-projects think about VR app
- Web3 app idea https://www.linkedin.com/feed/update/urn:li:activity:7163241083915776000?updateEntityUrn=urn%3Ali%3Afs_updateV2%3A%28urn%3Ali%3Aactivity%3A7163241083915776000%2CFEED_DETAIL%2CEMPTY%2CDEFAULT%2Cfalse%29
- intro to SwiftUI on VisionOS https://swiftwithmajid.com/2024/01/23/introducing-swiftui-on-visionOS/?utm_source=swiftlee&utm_medium=swiftlee_weekly&utm_campaign=issue_204
- Adapt app icon for visionOS https://www.createwithswift.com/adapting-your-app-icon-to-visionos/?utm_campaign=SwiftlyRush%2BMonthly&utm_medium=email&utm_source=SwiftlyRush_Monthly_97
- Blogpost about making good UI for VisionOS app https://www.createwithswift.com/ensuring-interface-legibility-and-contrast-in-visionos/?utm_source=swiftlee&utm_medium=swiftlee_weekly&utm_campaign=issue_206 

-------------------------------
Ivans Top3 cool ideas
1. Automated house plant maintenance (3)
2. Intelligent (electrical) wiring app (2)
3. Buys from local farmers (1)

Ivans Top3 doable ideas
1. Automated house plant maintenance (3)
2. Home/house construction planner app (2)
3. Buys from local farmers (1)

--------------------------------
Daan top3 cool ideas
1. Buys from local farmers (3)
2. Home/house construction planner app (2)
3. Automated house plant maintenance (1) 

Daan top3 doable ideas
1. Automated house plant maintenance (3)
2. Buys from local farmers (2)
3. Wine authenticity (1)

--------------------------------
Round 1 pet project ==> Automated house plant maintenance
Round 2 pet project ==> consider VR and spacious planning ideas (wiring, greenhouse)

===========================================================
Automated house plant maintenance
- What will be our MVP?
- Who is the user?
- What is user's happy flow within app?

Thoughts:
- image analysis app 
- connect to model that predicts plant maintenance

<<<<<<<<<
Daan:
I see two possible MVP products, depending on what we want/think is more feasible. We could either take the sensor-data route and start with mock data, or take the computer vision route and start with classification of house plants. The target user(s) stays the same for both ideas (imo, atleast): Adults and young adults who are interested in taking care of their house plants the proper way but do not want to invest the time in researching what to do and how/when to do it. The selling point should be UX and efficiency. The app should offer monitoring, insights, and action plans. 

MVP-Sensor data: User onboarding & generating of an action plan based on sensor data.
MVP-CV: user uploads image, classification model classifies plant -> proper care-taking plan is generated. Maybe this plan can be exported to calendar? 

===========================================================

Ivans:
Let's go computer vision route. Interesting twist could be using your own iPhone on a tripod to monitor plant. We can train model to recognise one plant, something popular here in NL (e.g. pannenkoekenplant). Would be cool if model can identify when watering activity happens. 
MVP could be onboarding screen - choose area where you live, choose how sunny your apartment is, choose on which side the plant is located (north-west-south-east), guide to set your iphone on a tripod. Then plant monitoring screen where we can show plant care metrics OR like a calendar where days are marked with red-orange-green depending on how plan is doing. There should be settings screen, where you can change onboarding settings. And it should have notification functionality - to remind watering or other actions.
>>>>>>>>>

Requirements
1) User onboarding
2) Uploading of image
3) Plant classification (model)
4) Preparing action plan
5) Export to calendar plant maintenance reminders
6) Monitoring of the plant (use image and analyse)
7) Live feed
8) Update action plan
9) Plant health calendar view
10) Action analysis via life feed (detect watering, detect light)
11) User authentication (track user's progress, across devices)
12) Show nearby plant/gardening store
13) Chat bot with your plant - how it feels, and how to help it