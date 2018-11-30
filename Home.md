# Welcome to the acebook-breakfast-club learning log!

### Week 1

* Monday 19/11: Added Travis CI, Heroku, read Rails documentation and getting started guide. Created posts page, did 'C' and 'R' of CRUD. Set up rubocop, simplecov, merged all branches into master. 

* Tuesday 20/11: Added Devise and Factory Bot. Added User class, plus functionality for editing and deleting a post. Test-drove development of the User model. Added user sign up feature, sign out button. Made posts show in reverse order, with a timestamp. Made posts save with a user id. Formatted the page and added Bootstrap for CSS. We had a lot of issues getting to grips with Rails and particularly routing, but by the end of the day we started to get somewhere!

* Wednesday 21/11: We did a load of stuff on tightening up our site navigation - adding redirects, links between pages, and a navbar. We added comments and likes to posts on the site, but the likes had quite basic functionality (you could like a post infinitely and each like would reload the page). Comments were revamped from using the Commontator gem to using pure rails functionality.

* Thursday 22/11: Added edit functionality to comments. Making unliking a post work. Exploring making likes work with JavaScript, jQuery. We got really blocked on edit functionality for comments and the JS like button, and so we left it til the next day to figure things out.

* Friday 23/11: Fixing edit and delete functionality with comments. Make edit function for comments disappear after 10 minutes. Made likes work using JavaScript instead of refreshing the page. Increased our test coverage to 99%!

### Week 2

* Monday 26/11: Today we got a lot of new requirements. We now have to migrate our deployed app from Heroku to AWS, create a mobile site and generally improve the look of the app, and add live chat functionality. In the morning we improved the visuals of our app by adding collapsibility to our navbar, completely changing the format for our posts, and showing comments on the posts index page. In the afternoon we struggled hard at deploying our app to AWS, getting errors left and right relating to ENV variables, rake commands, authentication, and so on. We did a lot of reading relating to setting up AWS Elastic Beanstalk in your local environment, and haven't managed to succeed just yet.

* Tuesday 27/11: Today we successfully implemented the live chat feature, using ActionCable and some CoffeeScript for dynamically rendering chat messages. This involved a LOT of reading about ActionCable, and a few online tutorials to help us. We also finally managed to deploy our app to AWS! The configuration took such a long time but it eventually worked, and our Heroku database was migrated successfully to the new environment.

* Wednesday 28/11: Fixing issues with our Travis CI. Fixing issues with CoffeeScript. Fixing issues with our Puma server. Trying to get our AWS deployed app to work with WebSockets, to enable our live chat feature to work. Adding a sticky footer to the page. Started working on the photo albums feature.

* Thursday 29/11: Designed the form for uploading a photo. Added a placeholder user profile picture. Finished the routes for the photo album feature. View for an individual album. Photo albums work locally, but not when deployed. Decision to move back to Heroku, as our AWS instance failed again.

* Friday 30/11: Trying to fix Heroku. Fixed Heroku. Photo albums feature working on deployed app. Team reflections. Updating the README. Writing the presentation.