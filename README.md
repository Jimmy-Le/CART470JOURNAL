# CART470JOURNAL

## (NEW) WEEK 12

This week I worked on setting up the deployment of the website on Render, replaced the .env file (cause it got accidentally leaked early), and minor cosmetic updates.

I was originally gonna work on admin password protection, but Tianshun said he will handle that and he did a pretty good job.
The website looks and functions really great, but idk how to feel about it.

I personally don't mind if it is AI generated, but my main issue is the lack of communication and the violation of our agreements during our in person meetings. We would come up with Figma designs or say what we wanted to do, everyone would agree, then the next week we would end up with 2 wildly different versions with conflicting features which would override work made by other team members at the last second.

For Render, it was pretty easy to setup, it uses the github repository directly and just internally runs the build and hosting commands. With a couple of modifications of the server files, it ran perfectly! It can also track specific branches for the deployment, so i created a new specific branch that we will eventually converge into.

![Render](./images/Render_Stuff.png)
![Render Dashboard](./images/Render_Dashboard.png)

Render also has its own space to enter in the .env variables as well as other secret files, so we don't have to worry about accidentally leak stuff.

## WEEK 11

This week we met up with the client and worked on getting database data on the website.

After meeting with our client, GLKWAEILORBJOEAJNBOABN AEOISL;DVKAENKBNAKWE AE JWGOWRJNLBWGRQNLKWGNLKERBLKBERNLKBRELKGRW
As a team\*, we decided to change directions **again** and follow along with a new version of the website that was not mentionned to the rest of us and very different from the figma design. But the client prefered it that way, so we will follow along for now.

Although with this option, most of the work done beforehand is down the drain. Fortunately the database and admin page stays, but It reallly sucks that all the setup put in place to make the website maintainable is gone.

Anyway, I updated and bugfixed the database to include the new mapID and bugfixed the admin page for connections. I also pair programmed with Arielle to help link the database with the front end for the island preview. We also made sure that it won't render anything marked as "not enabled" and we set up the language (only for the island preview)

Stuff to do left

- Add admin login
- Add data into the database
- Set up Deployment

## WEEK 10

This week I got the audio to work with the google drive, and updated the database to have all the fields that we will need.
The Admin page also is updated to be able to edit every field listed on the figma except for coordinates
ie:

- ImageHub (a small window with all the different images to edit)
- Small "hamburger" menu button for the actions
- linked islands dropdown for connections
- enabled status for languages and connections (so liz can maybe disable certain languages if they aren't ready)

There was also a "bug" i had to deal with, where the google drive api token expires when it is in the Testing build. So I had to push it to Production.

![ImageHub](./images/ImageHub.png)
![Hamburger](./images/hamburgerMenu.png)

The next step would be to create the Edit coordinates UI, but we will need to get the map working for that first so that we can have a nice visual indicator whenever we change the x or y positions.

## WEEK 9

This week we decided to reorient ourselves to get a cohesive project. Our first order is to make a figma prototype before touching the code. As such I made some figma designs for the Admin page, which incorporates some new fields that are required by my teammates such as Coordinates, Linked Islands, SVG Island, Decoration Picture

![Admin Prototype](./images/Admin_Prototype.png)

I've also created a new google account with its own mongo db database and the google drive api set up. I've manage to make the website allow upload to the google drive, but fetching it is still a work in progress. An issue rn is that the database holds a reference to the images, which means that if you manually delete from the google drive, the database is currently not updated.

![Google Drive](./images/Google_Drive.png)

For audio, i believe i can use the same system but make it funnel to a different folder, so once the images get working, it should be smooter to implement.

If we have time I could even split up the images folder further into its own category, but as of now it will all share one folder.

After that it will be all styling and helping out with integrations

## WEEK 8

This week I added in audio field for the database. There is also updated fields for a Connection, but it is currently unused.

I also worked on having a different page spawn when clicking "more details" on an island, but only the infrastructure for it is set up. I tried to figure out how to make islands use information from the database and pass it down using props, but it is incredibly difficult with the current codebase :(

I took a solid 3 hours just trying to figure out how to separate the islands, and like I got stun-locked and went around in circles.
So this week, I planned for us to meet up during class to reassess what we need to do.

I think the biggest issues we need to handle is

1. Clearly set tasks and stick with the tasks: We are sometimes working on the same tasks or working more than what was planned which overlaps with another person's domain.
2. Modularize The Code: Too many parts of the code are too built in with eachother.
3. Settle on Datatypes: We have different definitions for "islands", we need to merge both which means we need to figure out what info to have.

While i am kinda pissed at how things are being done, I don't really blame them as I understand that React is new to them and they are making good progress. The only issue is that we are accumulating an insane amount of technical debt and making it hard for all of us to work together.

## WEEK 7

This week, I worked on making the admin page!

While the code is like 110% AI generated, I made sure to read and understand what each part was doing and combined it with my own knowledge about this stuff. I usually don't like doing this, but since this isn't a programming class and we kinda have a deadline, i'll give myself a pass for now.

After meeting up with Liz during class this week, she showed me her AirTable database to help give me an idea of what kind of data she is used to working with. So for my admin page, I wanted it to have a similar table layout that she is used to working with.

![Base Layout](./images/admin_1.png)

The important features that I consider to have is:

- Create an Island Entry
- Edit an Island Entry
- Delete an Island Entry
- Enable / Disable islands easily (Requested by Liz)
- Upload and Select Images
- Allow for different languages
  - By having different sets of language dependent data on its own field
- Have a list of Connections that can be added / modified / deleted

I also included some quality of life features such as:

- Warning before deleting an entry
- Entry is highlighted yellow when it is not saved
- Success messages for any action
- Save all entries at once

![New Unsaved Entry](./images/admin_4.png)
![Edit Page](./images/admin_2.png)
![New Language](./images/admin_3.png)
![Image Selector](./images/admin_5.png)
![Overall View](./images/admin_6.png)

On the backend side, I made sure that all the POST, GET, PUT, and DELETE requests all worked nicely with the database,

Bugs & issues:

- There were some bugs / issue where my old Island Schema originally had a separate ID field which conflicted with the mongoDB auto-assigned id
- Everytime we need to update the schema, we will have to update a bunch of backend / frontend fields, but we can narrow it down to 4 main locations
  - schema file
  - server Router files (This is what is fetched / inserted into the database)
  - Server (If its a new thing we gotta mount the api link thing)
  - The functions that Loads, Adds, Updates the objects

There are still one thing that i haven't implemented, and its the deletion of images, but we can stall that one for now

## WEEK 6:

I planned to work more on the project during class time for this week.

But other than that, I added in a Routing system to help us separate our webpage into different parts as well as allowing us to work on different sections without constantly updating the main page.

I also kinda thought about the way data is gonna be organized in the database and the possible layout for the admin page.
![Database Plans](./images/DatabasePlan.png)

## WEEK 5: Website Components

What I did during this week was create some of the components that we listed out on the kanban.

- Island Lists
  - ![island list](./images/component2.png)
- Island Component (with Sherwin's starter code)
  - I didn't snap a pic, but it looks like an island
- Informational Component
  - ![information](./images/component3.png)
- Island Preview
  - Tags
  - Island Thumbnail
  - ![preview](./images/component1.png)

Other than that, I added in Tailwind.css to the project so that it is easier to style individual components.

This week has _not_ been it for me.

## WEEK 4: Setting Up

My task for this week is to research databases and set up the website.

### Databases

I created a [Figma Jam](https://www.figma.com/board/xuDRhRUVjItJ5sSZrH4wHU/Databases?node-id=0-1&t=04BX6yEVwJPMQP4k-1) to research 3 of the most promising database services that I could find.

**AirTable DB**

- Its really good for our client to easily add new entries to the database without knowing any coding.
- It also has a decent amount of storage space for its free tier (1 GB).
- However, it has a limit of 1000 api calls a month. Considering that we are not _that_ experienced with React and professional web development, we are probably gonna end up using all of the quota.
- Once we have everything properly setup, we can maybe revisit the idea of switching to this database if we need more space. Otherwise, the client was okay with using other databases as long as we provide an easy way for them to upload and edit information.

**MongoDB**

- I kind of worked with this one when I was in cegep. However it has been a while.
- It has an okayish storage size for the free tier (512 MB)
- It apparently is a part of something called the MERN stack (Mongo, Express, React, Node.js) which we were gonna use the other 3 for our webpage.
- It does have an online webpage to access the database, however it is extremely beginner unfriendly. As such, we will need to develop an Admin Page.
- I will use this to start, since it seems to be well integrated with react JS

**MariaDB**

- This one has a lot of storage _I think_ with over 64 TB of space or whatever the hosting site limit is.
- It is also FREE and open source
- It is technically more ethical
- But it does seem more difficult and it is a relational database, so it is less flexible.
- We probably won't use this one, but it would be good to consider if our client needs the space.

![database comparisons](./images/DatabaseResearch.png)

### Starting a website

We talked a bit about this in class with one of our friends who is super good at comp sci stuff, he recommended using React for the components which would be useful for making interactive and dynamically generated Arrows or something. I wasn't really paying attention but I also wanted to practice react some more.

At the same time, my personal concern was that we needed a server to handle database request, so I resorted to making a node.js server. I made one of these in a College class, so I know that it is possible, but now that i have AI at my fingertips, i can easily refresh my memory or follow along with its guidance.

I also connected to the MongoDB database, so that it would be easier for us to work on all the parts of the projects at the same time.

![React](./images/ReactPage.png)
![Database Table](./images/DatabaseTable.png)

### Potential Concerns

Hosting might be an issue, but alledgedly Render can handle hosting a node.js server and the frontend.

Since MongoDB is not very easy to manage, we are gonna have to create a decent UI to handle database operation, this will take away some time working on the project.

---

## WEEK 3: Visual Prototyping

After meeing up with Elizabeth Miller, we got a loooot of information and ideas of what to implement into our final product.
However, each new idea that were being brought up kind of conflicted with eachother design-wise.
For example, we had an idea of travelling to each island as a png of a unit that exists there (bird, ferry, snake, human), but if we want the map to have lined connection based on the type of topics, these two wouldn't look well together.

So we decided to try to convey our vision of what the website would look like either through canva or other media.
We also made it a point to elaborate on these 4 points:

- Navigation
- Information Presentation
- Visual / Art
- Connections

I decided to do a little hand-drawn animation, because that felt quicker for me to explain, especially when I am focusing more on the technical aspects of it, as I promised to make the app scalable and easy for the client to add more information.

![Map Prototype](./images/mapPrototype.gif)

**Overview Map:**

you see all the "Port" Pins where you can spawn at

**Navigation:**

Click on the nodes to navigate towards them, clicking on it again will confirm and do things (land / open description)

**Information presentation:**
Nodes on an island can be color-coded to represent different types of Nodes:

    Ports
    Pollution
    Island Description
    Etc

These nodes' colors should remain consistent for all islands

When approaching a informational node, it will pop up a little sign and users can click on them to access the Description View.

**Visuals / Art:**

    Nodes (Colored Circles, maybe with a Letter inside (for the colorblind))
    Landing on an island changes your character image
    Description View:
        Vertical List of bubbles that changes the view
        Big Image
        Side description

**Connections:**

    Colored Nodes
        We can maybe try having colored nodes from different island connect to each other
    Port Nodes
        Some that are innaccessible by boat can probably use port nodes between islands

---

## WEEK 2: Brainstorming

For our first brainstorming task that we did together, we suggested that everyone take 20 minutes reading through all the given resources and write down what we felt was important to include in the project.

Some things that I noted down include:

- History of each Island
- Island
- Connections between islands
- Historical figures
- Scalable app
- Local Fauna and Flora
- Pollution, Social Issues
- Zoom out node map?
- Connected segmented maps
- Big Map
- Landscape
- Notable Buildings / Infrastructure

We then took turns talking and elaborating about what we found important, and then drawing out an Interface that to get a clearer idea of how the project will look like.
Considering that the project description included a lot of references and a clear goal of an Interactive Map, our biggest concern is the scope and finer details of what our client wants.

Such as:

- Who are our target audience?
- What context will this be used in?
- Would they want it to be more artistic or education?
- Do they want it to be a downloadable app or web browser accessible?
- Are they gonna provide us with information about the archipelago or will we have to plan for research time?
- Do they want a scalable Map (they can add more information themselves / reuse for other projects), or a fixed map for this specific project?
- Do they want to have different languages?
- Do they want all the island displayed or to follow along with a select amount, focusing on the story of a set of islands

We will probably have more to talk and do once we meet up with our client and have a clearer idea of what the project will look like.

![Brainstorm 1](./images/brainstorm1.jpg)
![Brainstorm 2](./images/brainstorm2.jpg)
