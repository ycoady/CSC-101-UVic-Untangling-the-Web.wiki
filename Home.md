#Welcome to the CSC-101-UVic-Untangling-the-Web wiki!

##[Our playlist on YouTube!](https://www.youtube.com/playlist?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)
This list will continue to grow!  These short videos provide examples of using some of the tools that are actively used in agile practices and collaborative workflows in software development today! 

---
#The Full-Stack!  Front-end, back-end, and the analytics in between!

###[Video 1: "hello world" in HTML?](https://youtu.be/I9lKUJxjKa8?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)
What do we _really_ mean by "Hello World" these days?  

Yes, the content does SAY "hello world", but the world cannot see it (yet!) :)  I can open the file in my browser though, and use developer tools to view the contents.  Bottom line: files can be locally viewed, but unless they are offered up on an available Web Server, no one *else* can see them!

###[Video 2: Changing Code on the Nitrous Server](https://youtu.be/q7SVM0OZBAc?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How can we make content the WORLD can see?  

Instead of changing a local copy of web page, we can use Nitrous.io and it's Web IDE to modify files in your very own "container".  If you've used an HTML container, your index.html file will be available for the world to see!

###[Video 3: The Nitrous Dashboard](https://youtu.be/g7NDXOPEMJg?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do we set up our content to available on Nitrious.io?  

One way to do this is to create a free container on Nitrous.io!  The "dashboard" is where we can configure and a workspace and containers.  Containers need to be "started" up to be able to be accessed by the world!

###[Video 4: Adding Analytics](https://youtu.be/bYcgkywQT3s?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do we add Google Analytics to a web page?  

Google Analytics will allow us to monitor traffic coming to your webpage.  The trick is to paste in the "special" segment of JavaScript code with your tracking number right into the "head" section of your HTML file!

###[Video 5: 504 Gateway Time-out!](https://youtu.be/xmHhLHaiFXs?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

What does the 504 error mean?   

Your container can shut down if it's not active!  If you see an Error 504,  that means it probably has stopped running.  You can go back to your dashboard and fire it up though!

---
#Working collaboratively: GitHub for sharing!

###[Video 6: Pull Request](https://youtu.be/PQPGU7dFnYY?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do we collaborate on a shared set of digital assets?

GitHub will allow us to collaborate on files, merging modifications carefully as we develop our code (or any digital asset!).  This is _one_ very simple example of how you can make a "pull" request directly using the GitHub UI.

###[Video 7: Git on Nitrous!](https://youtu.be/QCu9il4l020?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

What is the relationship between our collaborative environment in GitHub and other development environments, like Nitrous.io?  

Bringing together some of the tools we've seen so far: Nitrous is the tool we are using to get a free a Web Server, and GitHub is the tool we using to get get a free way to collaborate on our code base.  Nitrous allows you to sync up with code repositories controlled by Git!

---
#Using Analytics!

###[Video 8: Guts of A/B testing](https://youtu.be/MlDO7MSYEYI?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How does Google Analytics manage A/B testing for us?  

Google Analytics allows you to set up simple A/B tests automatically!  The interface allows you to specify how much of the traffic you want to send to each of the "A" and "B" versions of your cite!

###[Video 9: Waiting for servers](https://youtu.be/nY8nv984cfo?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

What servers are involved in loading a webpage (and why is it taking soooo long)? 

Checking out the bottom lefthand corner of the browser window, you can see the servers you are accessing (and waiting for!)... :)  Accessing the SAME files locally versus going to servers for analytics and web content can be quite a different user experience!

###[Video 10: Experiments in GA](https://youtu.be/nvK3BRQ8LBY?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do we configure GA (Google Analytics) to automatically track what we want?  

Many ways to do A/B testing---here we can see how Google Analytics provides a straightforward interface for creating a new "experiment"!

###[Video 11: Analytics and Graphs Everywhere!](https://youtu.be/cBlKR1tAlrY?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

What kinds of analytics are used for understanding collaborative processes?  

When users all converge on a server, there is always the opportunity to collect and share data about what people are doing, and GitHub has some great examples of that! (sorry about the birds in the background!)...


###[Video 12: GA code, html files, and Nitrous](https://youtu.be/mF1tANNIs3k?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How can we bring together analyzing web traffic (Google Analytics) and comparing different options (A/B testing) in a webpage that the world can see (on Nitrious.io)?  

In A/B testing with Google Analytics (GA), the "original" gets an extra dose of GA code, in addition to the tracking code.  The variant just gets the tracking code.

---
#Merging and conflicts on GitHub!

###[Video 13: We are Merging!](https://youtu.be/CbFuezKKlDM?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do changes get merged in collaborative coding environments?  

When a group of people are all making changes to the same files, crazy things can happen!  Here we are "merging" (modifying the "master branch") the "pull" requests (the proposed changes) to our GitHub repo!

###[Video 14: Our First Conflict!](https://youtu.be/ytOs5dWN57c?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

What is a "conflict"?  

Sometimes pull requests cannot be merged without intervention!  Here, the conflict comes as a result of an attempt to merge a change that is out of date with the current master branch!

---
#Setting up a server: getting MEAN with Node, Express and Mongo!

###[Video 15: Git on Nitrous Server](https://youtu.be/bO5RP_bcBug?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do we keep the webserver code up to date with (in "sync") the main copy (the "master branch") in the repository?   

Our webserver is running on Nitrous, and our master branch is there on GitHub... Here we show how "git" can be used in your Nitrous container to keep the two in sync!


###[Video 16: Creating a Nodejs Container](https://youtu.be/vDKXmrwx-Og?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do we start to support functionality on the back-end?

There would be many ways to configure a back-end. One way is to consider using JavaScript, meaning it is not just for front-end only!  Here we see how to create a new virtual container running Node.js, which can support functionality on the back-end as well (stay tuned!).


###[Video 17: Installing MongoDB](https://youtu.be/f2oQtsfA7ro?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do we install more software on a virtual container?

Again, a lot of different ways to do this, but this video shows one small example of installing a database (MongoDB) on a virtual container (Node.js on Nitrous.io) at the command line.  Stay tuned, we will use this later!

###[Video 18: Installing Express](https://youtu.be/Of1FDB1AMb0?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do we install a little more of the MEAN stack on our virtual container?

Now that we have MongoDB, and Node.js, we need Express!  This video demonstrates installing Express from the command line of our virtual container on Nitrous.io.  This time npm is used!

---
#Data Visualization: charts and maps!


###[Video 19: Data, Maps, and Zip files](https://youtu.be/MKn94The28o?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do I use Google Maps on a webpage, with a "marker" to show a specific location?

This is a quick example of how to set things up!  The code is on our GitHub repo, and you can test it out locally on your own machine!


###[Video 20: Data, Charts, And Git](https://youtu.be/hNTVHGD_LJQ)

How do I put charts and graphs on my webpage?  

In this example, we use Chart.js with some JSON data to set up a simple bar chart.  This example is on our GitHub repo, and this video we show how to use an editor (Sublime in this case) and "git" to push some examples up to our repo!

---
#Development environment: how to play with code downloaded as a .zip file from GitHub!


###[Video 21: Development Environment (Part 1)](https://youtu.be/g5fQ5q2eITA?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do I set up tools so that I can start to develop my own webpages locally on my machine?

Here we see how to download a compressed archive (as a "zip" file) from GitHub and start to edit the code locally using an editor (Atom in this case)!

###[Video 22: Development Environment (Part 2)](https://youtu.be/kyPnhvA7e-I?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do I modify code downloaded as a "zip" file from GitHub?

Workflow in our "Dev Environment": the editor (Atom in this case), a "repo" (code repository) unzipped from GitHub, and the subdirectories of code and images.  Note all changes are LOCAL unless you update the repo!

---
#Creating and debugging a map for Victoria!

###[Video 23: Sample Map of Things around Victoria! (Part 1 of Victoria Map Example)](https://youtu.be/9TD2cGF8nmk?list=PLP0MTopvRtxC3YkEeNuq1XUpuZvOamDH1)

How do I use JSON from an API like FourSquare to plot things on a map?

This sample rejigs the example from GMaps to plot events and nightlife in Victoria, using the data returned from a service like FourSquare.  There are ways to improve it, but it is start! :)

###[Video 24: Debugging map of things to do around Victoria! (Part 2 of Victoria Map Example)] (https://youtu.be/XD0gTL8jCY4)

How do I debug errors in my JavaScript using Developer tools?

It can be tricky to debug JavaScript for sure!  One way to go is to open "Developer Tools" and look at any errors that get reported.  Typically, you will be able to even see the the file and line number, which is a good place to start!


###[Video 25: Using "Alerts" for Debugging (Part 3 of Victoria Map Example)] (https://youtu.be/ptv_vyA1KtY)

How can I tell what is happening when my JavaScript is running?

In JavaScript, you can send yourself little "alert messages" really easily to allow you to see that is happening as your code is running!  In this example, we had one already in the function that was drawing the map, and here we add another *in* the for loop to report on event object!  It's not very informative yet, but we will get there! 


###[Video 26: Using "Stack Overflow" to get advice on errors we encounter! (Part 4 of Victoria Map Example)] (https://youtu.be/-bNTMMfsF1M)

What do I do if I can't figure out the error myself?

WELL, this happens a lot, so we had better come up with some great strategies!  One thing to do is to use our Slack channels, just to connect to see if others might know what the problem is.  But the truth is there is an ENTIRE WORLD of programmers who have been sharing advice for a while now!  Check out Stack Overflow!

###[Video 27: Retrieving and Understanding JSON!  (Part 5 of Victoria Map Example)] (https://youtu.be/pL4WGvLBUIE)

How do I get data from a server?

In a very simple example, you can query a server directly from your browser (or within JavaScript!) and get data back that is formatted in JSON (JaveScript Object Notation).  JSON formatters and verifiers are available for trying to understand data in that format!

---
#A little work on the back-end!


###[Video 28: Getting a workspace for a Database using Nitrious.io] (https://youtu.be/bDH-mEiEAFs)

How do I get started putting data into MongoDB?

In this example, we look out using Nitrous.io for a backend running MongoDB and Node.js.  Specifically, this short video just illustrates the setup, where the data file is stored, and the script for a simple web server.


###[Video 29: Plumbing!  Connecting Mongo and Node] (https://youtu.be/Z-tg8E8oH3o)

How do I connect database search results on the sever with the client?

This is ALL about good plumbing!  Here we look at an example of MongoDB and the "restaurants" data from NY, and query it using the Node.js driver magic.  We first find all the restaurants with a given zip code, then report those (as a big string!) on a webpage delivered to the client through the browser.

---
#Playing with Maps for your Apps!

###[Video 30: Plumbing with KML files!  Displaying on Google Maps] (https://youtu.be/i0TZogDRNSg)

How do I load the city's bike routes into a map?

Luckily, the city is creating files that we can access and use in the apps you are thinking of building!  In this case we have a KML (Keyhole Markup Language) file of all the bike routes, which we can load into Google maps.  

###[Video 31: Adding Markers: User Input through a Button!] (https://youtu.be/2AZBN9nTgqM)

How do I introduce user input for placing markers?

Users can interact with maps through a variety of ways---we've seen how the information shows up on the  bike routes when clicked.  Here we show how a simple button can be used to drop a (randomly placed) marker on a map as a first step!

###[Video 32: Plotting Restaurants as Markers from Mocked up Data!] (https://youtu.be/okSWD4nhZU0)

How do I connect a user input with a coordinate lookup?

Here we show a very simple example, using mocked up data for restaurants that we will hook up to a service later!  The user can click on a restaurant name, and a marker will appear on the map.  The intention here is to show you how the "internal plumbing" works between functions!

###[Video 33: Voting by Clicking on Map Markers!] (https://youtu.be/JjHEDFti7sg)

How do I add to the "vibe counts" associated with events that are markers on a map?

Clicking on map markers could be one way to increase the number of "good vibes" an event has.  Here we look at one way to do that, by adding "listeners" for clicks, and updating our local vibe counts accordingly.  Notice that is we will have to come back and fix the plumbing here, because we need the new counts to held on the server, so that everyone ELSE can see them!

---
#Experimenting with JavaScript!

###[Video 34: Playing with Code!] (https://youtu.be/f6mKwSSaTJs)

What is the most important thing to learn when coding?

There is a lot of "what" in learning to code in terms of syntax and semantics, but the "how" is really critical too!  Incremental testing, playing with code, seeing what happens, getting it to run and BREAKING it is essential for success!  Here we show a little on how to get started coding using atom and a browser with developer tools.


###[Video 35: Strings as part of your Orchestra!] (https://youtu.be/FKwkDU44J38)

What operations work with "strings"?

Strings represent a special data type that consists of a sequence of characters delineated by quotes (either "" or '', depending on preference and nesting!).  That might sound a little dull, but you can do a LOT with data that is stored as a string!  Here we look at changing characters from lowercase to upper case, concatenating, and checking for equivalence.

###[Video 36: if (this) then {that}!] (https://youtu.be/3StjQg9bcvw)

How do we make decisions in code?

Determining if something is "true" or "false" allows us to control what happens in code!  Here we show some simple examples using strings and comparison operators.  Basically, if we want to select one of two options, we use if/else, but we can nest these statements for more options!


###[Video 37: Objects, keys and values] (https://youtu.be/zSe6yY6L0oI)

How do I access and modify objects in JavaScript?

As we've seen so far, objects can be defined as a list of keys and values, where a value can be another list of keys and values!  Here we show a simple example of how to declare an object, access a value within the the object, and modify it's contents.

###[Video 38: I demand Arrays!] (https://youtu.be/22aqeSaDTfA)

How do I access and modify data in an array?

Arrays allow us to store data, including objects, into a structure that can be indexed by an offset.  This is really handy because we can easily access one element of an array, or all elements of an array using a for loop!  Here we show a simple example of declaring an array, access it's elements with a for loop, and adding a new element to the end of the array.

###[Video 39: Functions, parameters and scope!](https://youtu.be/Sk-ss2U7sCQ)
How do I declare a function and communicate with it?

Functions allow you to break up your programs into reusable segments of code that can take in inputs and provide output!  The inputs are fed in through parameter lists, and output typically comes from a return statement.  Here we see a simple example that demonstrates the concept of scope within a function. 

---
#Wrapping it up: A Complete Full-Stack Example!

###[Video 40: Handling Simple GET requests on the Back-End](https://youtu.be/Sj8MGZn-3do)

How do I use Node and Express to handle GET Requests?

Setting up a simple REST (Representational State Transfer) API to handle GET requests typically involves a callback function that sets up return value.  Here we see several simple examples where the back-end server is built using Node.js and Express.js on Nitrous.io.  


###[Video 41: GET some HTML!](https://youtu.be/YS_IhF9yjfE)

How does a server provide a simple webpage?

Just as the previous example showed how to return JSON to GET requests, HTML and other content can also be returned!  Here we show a very simple example where a tiny webpage containing an HTML form is returned from our Nitrous server running Node and Express. 

###[Video 42: A Simple POST!](https://youtu.be/Dlq-nXKgcdY)

How does the client send data to the server from a simple webpage?

The HTTP verb that sends to data to the server is POST.  Here we show a simple example of entering data into an HTML form and sending it back to the server.  The data is added to an array for temporary storage.  Note however that this is a little short of "full-stack" because the data is not persistent!  That is, it is not stored in a database or a file, so if the server needs to be restarted, it will be lost!

###[Video 43: Playing with Mongo](https://youtu.be/Vn2xViAEBo0)

How do I store and manage data on the server?

Databases provide a slick and efficient means of performing common operations on your datasets (finding, adding and removing elements!).  Here we take a quick look at MongoDB's CRUD (create, read, update and delete) operations working directly with the sample New York City restaurant database at the server's command line interface. 

###[Video 44: THE FULL-STACK!](https://youtu.be/GT5lJu6XAQQ)

How do I tie alllllll of this together, front-end and back-end?

The code to serve up the front-end to a client and maintain the back-end on the server needs to be written with a lot of error checking and recovery in mind!   Putting most of that on hold for now and throwing caution to the wind, here we look at a simple example based on our bike routes in Victoria.  Reports are kept in a Mongo database on the server, and shown on a Google Map.

###[Video 45: BEYOND THE FULL-STACK! :) (coming soon...)]()
