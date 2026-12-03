# CART-470-Personal-Project-Journal
This is the project journal for CART 470.

### Journal Entry Week 2

&emsp;Our project - an interactive soundscape to explore the Concordia campus - has begun relatively smoothly. Since we have not yet met with our client, Florian Grond, the vision for what the final product will look like is a little vague and varies slightly between each of my team members. For example, the project brief describes select points of interest around the Concordia campus wherein the soundscape experience would occur, but some group members believed travelling between points of interest should happen within a 3D space, whereas others (me included) believed these locations should be navigated via the campus map. Hopefully, after meeting with Professor Grond, our differing visions will converge, at least temporarily. 

&emsp;Looking into the resources available, as well as the resources given by the great guest speaker, Professor Grond, and some classmates, it has become clear that our project won’t be built from the ground up but rather would be more of a cohesive organization of various assets (topolocal maps, floor plans, immersive audio). We initially saw this project as a grounded, straightforward tour of the school; however, after our presentation, we realized it can be much more creative and abstract than we planned. It is an art project, after all. Furthermore, we have since realized that aiding the visually impaired should be incorporated into our design.

&emsp;Regarding the work we have done in preparing to meet the client, our group has gathered some background data about Concordia’s campus, finding a floor map of one of the buildings which includes a 360-degree view of one of the rooms (found at https://www.concordia.ca/hospitality/venues/concordia-conference-centre/main-floor-plan-seating-capacity.html). We also formulated some questions, created a Photoshop mock-up of the basics of the project, and coordinated a Discord server and Fizzy board.

<picture>
 <img src="CART 470 Initial Prototype.png">
</picture>


### Journal Entry Week 3

&emsp;The meeting with Professor Florian Grond went very well. It lasted about an hour, and in that time my team and I were able to get a much better picture of Professor Grond’s vision. He emphasized many of the aspects we should prioritize, particularly how this project should be accessible to individuals with visual impairments and how we should simulate the Concordia campus so that they could better experience it via immersive 3D audio. 

&emsp;During this conversation, Professor Grond mentioned numerous pieces of technology that he expects us to use, such as a specialized multi-channel microphone for sound, a 360-degree camera available at the CDA (or a simple cell phone panorama) for the visuals, and audio software like Eclipsa and IAMF for sound configuration. One key detail we learned was how we were expected to record the audio ourselves, which went against our initial assumption that the audio would be provided (as stated in the brief). Managing surprises like this is important in project development, so we adjusted our timeline to give us time to record audio before embarking on the rest of our tasks. Luckily, we are still in the research phase, so this adjustment was very minor.

&emsp;Regarding research, my team and I have split up research responsibilities so that each of us would take time to become better informed about these new technologies. I took up the map navigation feature and looked into how to access the Google Maps API, how we can utilize Google Street View vs. the regular map, and what it would take to integrate these features into a custom-built website. From what I’ve deduced, the Google Maps angle is our best bet for traversing the Concordia campus across downtown Montreal, but would be insufficient to navigate within each Concordia building. For that, we would need to access floor plans, which should be available upon request. We also learned that, in terms of taking artistic liberties, he would prefer for this project to be more straightforward than abstract.


### Journal Entry Week 4

&emsp;This past week, our group divided up work based on our particular skill sets. Daniel experimented with implementing location-based sound in a 3D space; Andre worked with a 360-degree camera to capture a navigable immersive space; Jeboy and Willy conducted further research on alternate approaches to our project; and I began working on a website layout using Figma. Since building a platform to connect all the different pieces of data is as important to Mr. Grond as the data itself, our group has placed an emphasis on the web-development side of this project. This past week, I embarked on a crash course to learn the Figma software, then drafted designs for the landing page, map page, and the soundscape page, basing the styling on Concordia’s official website - mirroring the font types, colors, and layout. Delving past the superficial elements, I also began brainstorming ways to make our website more accessible for those with visual impairments. Simplicity and visual clarity are key design philosophies of our website, and we aim to add features such as a colorblind mode and voiceover audio for the important information (such as the location names when navigating the map).

&emsp;In addition, my team and I met with Mr. Grond over Zoom to share our progress and discuss how it aligns with his vision. He seems very pleased with the work we have so far and has conveyed how our current efforts align with his vision, but has expressed that we should focus more on integrating higher-order ambisonics rather than our current, much more basic sound files. As a group, our primary goal is to help scale up Daniel’s prototype to handle more channels for higher-order ambisonics, and to make the pivot from Figma prototyping to actual web development programming in Visual Studio Code. 


### Journal Entry Week 5

&emsp;The map is a core feature of the website as it is the primary method by which users can access the visual/soundscape experiences. Furthermore, since the goal of this project is to construct an immersive audio-based experience for those who may or may not be familiar with the Concordia campus, a map is essential to bring all the audio/visual recordings together and ground them in a relative space. I volunteered to handle this portion of the project, which began with expanding the Flask-based website layout designed and developed by Andre and me, and implementing some sort of interactive map API. The most obvious choice was the Google Maps API, as it provides high-resolution maps that let users navigate the entire world, zoom in and out on specific regions, and enable complex map customization features for programmers. While many of the features fall outside the scope of the project, this API would be perfect for the Concordia Soundscape Explorer. However, further investigation of the billing information for the type of map suited for this project reveals a strict credit limit restricting our use of certain mandatory features.

&emsp;While this isn’t a deal-breaker, I decided to research various alternatives to Google Maps that would suit a prototype, eventually landing on the open-source Leaflet software (https://leafletjs.com/index.html), which does not require an API key and offers all of the features needed for this project, such as interactive map markers, customizable map icons, and restrictions on map boundaries and zoom levels to confine the map view to the Concordia campus. The main trade-offs compared to the Google Maps API are a lower map resolution, constrained map modifiability (no option to disable store names, street numbers, traffic lights, etc.), and map markers are not fixed in the same location if the user zooms the map. My temporary solution to the latter problem is to simply disable zooming, though zooming would be a great feature to keep in the final product. On a positive note, the main functionality of clicking on icons to transfer to the “Explore” audio-visual page works. Once the database gets set up, each of these markers will contain an audio and image ID that will be sent to the “Explore” page, allowing that page to populate its contents based on specific soundscape assets stored in MongoDB. This code was uploaded as a branch to our GitHub repository.

&emsp;Once the map is refined, Professor Grond has given us advice on how to tailor the map to users with visual impairments who don’t rely on a mouse cursor to navigate. He advised us to create a list of the locations alongside the map (corresponding to the same markers) that users can navigate through using arrow keys, which will read out the name of that location and enable users to access its unique “Explore” page. Implementing these features is next on my list of priorities after finalizing the map.

<picture>
 <img src="CART 470 Map Page V1.png">
</picture>

<picture>
 <img src="CSE Github Repository.png">
</picture>


### Journal Entry Week 6

&emsp;This past week, I spent much of my time modifying the Leaflet API to fix notable map bugs and create popup windows for each point of interest that include a preview of the location, its name, a static image, and a link to the actual soundscape page. 

&emsp;As I mentioned in my previous journal entry, the most notable fault with the map is the map markers, which were not fixed in place. The previous version of the map created inconsistencies with the markers' positioning across different browsers. This was especially notable with the intersection markers, which were correctly displayed on the street on Firefox, yet located on top of buildings on Safari. This problem is exacerbated by the zoom levels, which caused the markers to drift from their initial positions. The solution was an issue with the anchor point and required manual adjustment to ensure the markers remain in place.

&emsp;	With this error fixed and the zoom functionality enabled, I briefly updated the design of the markers for better visual cohesion, replacing the clunky building icon with a simple square to set it apart from the street view, as well as removing the text from the icons themselves. I also continued to work on enhancing the flow between clicking on a marker and navigating to the soundscape explorer page. Previously, clicking on the marker would navigate directly to that page, but we decided as a group that showing a preview of each location would be much more intuitive. Fortunately, Leaflet provides a popup mechanism that can display text when a marker is clicked. Modifying this feature with basic JavaScript, I was able to change the code so the popups appear when the user hovers over the markers, and then began structuring an HTML template for the locations to display key information. As stated, previews will contain the location’s name, a static image, possibly a brief description, and a button that links to the soundscape page. These buttons will be unique for each location and will send an identifier to the soundscape page, so that it can fetch that specific location’s data (sound and visuals) from the database to fill out the page. Our team still needs to gather materials and structure the database by location ID, so the buttons only provide a basic link for now.

&emsp;Unfortunately, we were unable to meet with Professor Grond for this class due to him feeling unwell, but we have reached out for input and are awaiting a response. Our next steps as a team are to record data, fill out the database, implement the ambisonics in HTML, and work on our midterm presentation.


### Journal Entry Week 7

&emsp;Midterm presentations were on the front of our team’s mind this week, and we dedicated much of our time to refining Version 2 of our prototype and building our PowerPoint slides. We separated our work on the PowerPoint based on the project tasks, where we described and prepared a speech for each of our individual responsibilities. I referenced my previous journal entries pertaining to the map and condensed weeks of work into a select few slides, touching on my objectives, struggles, and plans for the future. 

&emsp;This was completed in parallel with the development of Version 2. Based on Professor Grond’s feedback on our current prototype, we formed a list of the most pressing alterations/additions and began chipping away at them through the week. Andre and I worked on improving the map view, setting the Map Page as the landing page as opposed to the previous placeholder Home Page. We also enlarged the map itself to take up the whole screen instead of just a small square. In the header, we included links to an Information Page and a Creation Page, which provide context and will eventually allow users to post their own location data. Additionally, we finalized the popup previews of the map markers, which we changed so that they appear ‘on click’ as opposed to ‘on hover’. Then, we created an HTML template for the popups that displays the location title and a button to link to the Explore Page, as well as added spaces for later additions of the thumbnail image and description. In the meantime, my other group members developed the Explore Page. Finally, we hosted the new prototype online, though we decided it would be easier to demonstrate the project locally for our presentation.

&emsp;Gathering material for the Explore Page is still a main priority. Following that, we need to structure the recorded data in a database to populate the Explore Page with each location’s data, which will take us to our next major development milestone.


### Journal Entry Week 8

&emsp;Leading up to the midterm presentation, there was a rush to get our project demo ready to showcase, including refining all the design and functionalities we have been working on. We managed to develop a really strong base, which effectively laid out the main sections of our project, which was a huge step for our group. Now we have entered another stage of our project, which requires us to gather materials before we can continue development. 

&emsp;Following our presentation, we took stock of the feedback we received from the class and took note of the comments given by Professor Grond, who seemed satisfied with the current stage of our program. We told him that we were now in the position to gather materials and asked him to loan us his special ambisonics microphone. Unfortunately, he said that he wouldn’t be able to loan it until the class of the 11th. Since we cannot flesh out our database, populate the website with a list of location data, or develop many accessibility features without first uploading content, our development progress slowed temporarily. While waiting for Professor Grond, we polished the website by writing an About page, tweaked the Explore page to make it more straightforward to use, and researched alternatives to our Map page. We previously made a conscious decision to steer away from using Google Maps, but the customization offered by their API makes it very enticing to create a more visually engaging experience. 

&emsp;During the class on November 11th, we met with Professor Grond and gained access to his special Ambisonics microphone. We recorded three audio clips of approximately 3 minutes each to test how well they will integrate with our current technology setup. After we confirm these audio clips can function with our prototype, we will record seven or more samples and capture 360 imagery of those locations to store in our database. Once this has been completed, we can implement the final essential features, then focus on developing experience enhancements and accessibility. 


### Journal Entry Week 9

&emsp;After much planning, we were finally able to reacquire the Ambisonics microphone and finish our second batch of recordings. As a team, we ventured out with this microphone and a 360 camera loaned by the CDA and recorded/captured 8-10 locations around the Concordia campus. Although this media is not a definitive reflection of the Concordia experience, it is a significant step in the right direction and allows us to continue development on our website. With this content uploaded to a database, we are now able to structure the fetch requests to populate the Explore page with the corresponding location data, moving away from our current state of a single hardcoded location. In addition, once this structure is in place, we will now be able to fill out the location information held in both the map icons and the location array. 

&emsp;For the remaining few weeks, our task list includes building the database/website interactions, formatting location information on map icons, creating the list view containing locations & location information, making a landing page asking users if they require visual assistance (directing them to either the map or list accordingly), informing the users of the project’s purpose and how to use the website, and simplifying the UI on the Explore page to enhance immersion. I have chosen to aid with the database/fetch request construction and the landing page.


### Journal Entry Week 10

&emsp;This week, I created the List page, which is a major development in our website’s accessibility. Initially, I designed it to work with the hardcoded test locations we implemented, but I finally managed to get it to fetch the locations from the database. Since the locations are meant to populate both the map and list simultaneously, I configured a system to fetch the location name, description, and Explore page data and store them in a JSON database. This way, I can configure both the Map and List pages to automatically pull from the same shared pool, ensuring their respective information does not diverge. Andre handled the actual database (JSON formatting) side of things, while I made it so the data appears on each page. The array is also dynamically sized, showing anywhere from 0 to n locations that users can navigate through. This is necessary because Professor Grond has expressed an interest in uploading location data himself and wants the process of adding a new location to the website to be as autonomous as possible, where all he has to do is upload the data, format it in the existing JSON database, and the website does the rest.

&emsp;Aside from the map, we programmed almost every part of the website to be navigable using the keyboard. Once the user lands on the website, they are taken to the map page, which will first display a tutorial, informing users of important background information and providing them with instructions. It is programmed to appear automatically once when the website is first opened, and can be opened again from the sidebar. This tutorial, developed by Daniel, is screen reader friendly and can be traversed using the arrow keys. Then, users have the option to choose the list view, which I also designed to function with the keyboard. The list immediately receives focus, allowing users to traverse the locations with arrow keys and select each location’s Explore page with ‘Return’. 

&emsp;The List page, in addition to displaying all the locations, also provides a preview of each location’s 360 image and a brief title and description for each location selected, mirroring the data found on the map. Once a user enters a location’s Explore page, they are taken into the audio-visual experience I described previously, which has been updated with a cleaner UI and more intuitive controls by Will.

&emsp;Professor Grond hasn’t given us any specific feedback on this version, other than encouraging us to finalize the functionality. He has offered to provide us with a couple of users for user testing in the next week or two, a process which Jeboy has offered to handle.


### Journal Entry Week 11






### Journal Entry Week 12
