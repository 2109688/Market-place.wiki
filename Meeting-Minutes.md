# Scrum backlog refinement 
_6 April 2021 _

**Members present:**

Rylan Perumal (instructor)
Shlomo Brill
Moshe Brill
Sithole Tawanda
Shan O’Neil (minutes writer)
Sisonke Msezane
Yaakov Bril
Vusumzi Booi (meeting organiser)

**Members missing:**
None

_Three user stories:_ Registration + Login + Homepage (For Sprint 1 only Registration and Login are expected to be done)

If user has an existing account, then they can log in with their credentials, else they can register for account. 

For login we can have the user login using either their username or email address and password (We chose username) 
For registration we want to capture their first – and last name, date of birth, email address, username and password. 

Passwords need to be encrypted. 

_Backlog_

After the Login/Registration the user should be taken to a homepage and the products should be displayed on the home page. 

Products should be displayed similar to how it would look on a site like Takealot/Amazon 
It should be a set of row where each row represents a different category of product and each column in a row should represent a different product in the category 
Each box could contain a picture of the product and underneath the picture the product name and price (This is just an example of what would be seen as acceptable) 

For now, just add random products to the database (5-6 categories at least and add products under each category of the database, use fake data for now) 
We don’t have to use a SQL database, but we need to maintain database integrity (relational integrity). 

Each product should be clickable and when you click on an object it should open a modal for that object. 
The modal should show a bigger picture of the product and if there are multiple pictures of the product it should allow you to scroll through them (This is an unimportant down the line feature) 
The modal should have the big picture, product name, price, product description and how much stock we have of the product. 
We can consider storing the single image in an array so that in the future being able to add multiple pictures will be easier to implement. 
The next step will be to add a buy button for each modal. 
Another thing to add to the backlog is some sort of navigation bar, a cart and order history 

_Security_

Don’t use HTTP, use HTTPS/SSL, low priority issue (second sprint) -Be warned, setting up an SSL might take sometime depending on how comfortable we are with them. 

_Interface_

Focus on functionality before trying to make things look amazing and fit to any screen size, but Rylan does want things to look good once we have functionality dealt with. 

_Sprint 1 vs. Sprint 2_ 

User Stories needs to be done for this sprint and the backlog can be worked on for sprint 2. 

_Other_ 

In 2nd semester we MIGHT develop an app, but for now just worry about the website.
 
Setting up everything on Taiga? Set up the user stories Rylan gave us and a product backlog for everything, write everything in user story format. 
Each user story should have at least one acceptance criteria but most will have more. For now, only worry about doing this for the ones in the current Sprint. 

After we put it all onto Taiga, we can split the user stories up into different tasks.
 
Use GitHub for version control. 

If the user gives the correct login: Take them to the home screen. Wrong logins: Return an alert to the browser. 
Homepage doesn’t need to be done for Sprint 1, but it’s highly recommended we at least start on its user story and we should have one for now even if it’s only a blank page with the words “Home screen” 

Most people use a GraphQL/Key based database, but a relational database is much easier 
 
