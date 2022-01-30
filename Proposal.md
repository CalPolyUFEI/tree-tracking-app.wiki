## Minimum Viable Product

As per discussions with Dr. Yost, our minimum viable product will be a web application that has the following:
- An actively updating tree counter
- A map that shows the trees planted
- Each tree marker on the map will show: 
   - Tree Species (tree name)
   - Location
   - A photo from the submitted photos
   - Date planted
   - Name of person or group that planted the tree
- The ability to register a tree through a form. The fields are:
   - Tree species
   - This is selectable from a dropdown
   - Location
   - Photo(s) of tree
   - Date planted
   - Checkbox for if submitter is okay with being contacted
   - Email or phone — optional field
   - Whether the tree needs to be adopted
- Upon successful submission, user is shown the tree on a map and its related tree number as a new page
- Verification process by admin (Dr. Yost) of a submitted tree. This is a page to view newly submitted trees that allows:
   - Editing any information that was submitted about the tree
   - The tree(s) to be discarded
- A fully functioning navigation bar
- A footer that links users to Cal Poly and the City of San Luis Obispo to give accurate credit. Dr. Yost’s information will also be here in the case further contacting is needed

## Mid-Tier Goals
- An information page
- “Ticker” of most recently planted trees

## Stretch Goals
Along with the features described in the minimum viable product, our web application will contain:
- User sign-in and signup workflow.
- Upon successful sign-in, the user can additionally:
   - View their tree submissions
   - Allow submissions that have not been verified to be edited
- Create page for tree adoption:
- Shows map of trees that do not currently have a maintainer
- Allows user signed in to adopt a tree
- Provide Yost/admins email on tree submission
- Provide user email on tree submission if submission has email filled out
- Provide Yost/admins and adopter an email upon adoption

## Technological choices

#### TypeScript

Even in languages like Python, when writing a larger application you'll often want to specify types of some sort. When we have a "User" object composed of 6 different, nested properties, using TS instead of just JS provides a meaningful way to make sure the data we are passing around has the correct contents at least at transpile type. Editors also can outline errors and provide autocomplete based off of better typing. Overall, it creates a safer, more correct application for very little additional dev time. All in all it makes our code safer.
React
React is a popular frontend library that most of us are familiar with. It has all the capabilities we need to build a website's frontend in a quick, clean, and documentable fashion.
Express

This is just a server framework that is easily learned and used to create a backend for an application. It is also easy to make serverless, which is always good for making our app more cost effective on most platforms.

#### AWS

We are at least a little familiar with AWS and what it provides, which is nice. AWS also has its  CDK which can be used to write code that deploys infrastructure, allowing for quickly tearing down an application and rebuilding it with little hassle. We also have the most interest in it as a cloud provider.

#### MongoDB

Mongo is a NoSQL database that is great for prototyping and storing data with little connection to each other. Right now, the only real relation we have is a user to a given tree, which is not reason enough in our opinion to use SQL for now.


## Timeline and Division of Labor
The following timeline is shown in two week increments to show what we would like to be done by the end of these weeks to showcase to both Dr. Yost and Dr. Ventura the following Monday. 

**Note**: Along with each task listed, a good level of testing will also be completed

### Quarter 1
- End of Week 5
   - Nav bar created (Jen)
   - Ability to switch to each section of scrollable page available
   - Footer made (Ben)
   - Setup Mongo backend infrastructure — Atlas (Ben)
   - Research best solution possible for map, get a good sense for what possible APIs available, etc. - start some implementation (Sarah, Eshley)
- End Week 7
   - Skeleton of content on each page (Jen)
   - Have good progress on the map (we believe that this will be our biggest bottleneck so it is hard to give an exact estimate here, especially since none of us have experience with building or working with maps) (Eshley)
   - Implement tree counter logic- at least display the number of planted trees and have it updating upon a registration of a tree (Sarah)
   - First iteration of tree registration form done (Ben)
   - Create schemas for a "tree" (Ben)
   - "Trees" can be retrieved (GET) from the backend (Jen/Eshley)
   - Work on surrounding bugs, testing, and issues (Sarah)
- End of Week 9
   - Have form submission be completely done with type, input validation and everything (Ben)
   - Trees can be POST and PUT to the backend (Jen/Eshley)
   - Start implementing the animation side of the tree counter - tree silhouette filling up and number counting up (Sarah)
   - Further progress on the map (Eshley)
   - Develop the post-registration submission page (Jen)
   - Start working on the admin verification page (Ben/Sarah)
   - Work on surrounding bugs, testing, and issues (Eshley)
- End of Finals week
   - Have first iteration of map for registered trees done (Eshley)
   - Have nice looking animation for the tree filling done (Sarah)
   - Work on surrounding bugs, testing, and issues (Ben, Jen)

#### Quarter 2
- End of Week 1
   - Have admin verification page almost if not fully done (Ben/Sarah)
   - MVP should be done here
   - Make components for the “ticker” (Sarah)
   - Work on the sign-in/sign-up form (Jen)
   - Add backend schema for user and connect it to trees (Ben)
   - Start developing the Tree adoption map/page (Eshley)
- End of Week 3
   - Dive into AWS infrastructure (Sarah/Ben)
   - Backend middleware for authenticating user/user type (Ben)
   - Continue development on tree adoption map/page (Eshley)
   - Work through logic for adding a user/ sign-in logic (Jen)
   - Complete the ticker logic (Sarah)
- End of Week 5
   - Look into possibilities of what email sending will look like, for all cases (Jen)
   - Start developing the user’s hub page, the page they first see upon login (Sarah)
   - Have all AWS infrastructure deployed (Sarah/Ben)
   - Finish the tree adoption page (Eshley)
   - Start working on the information page (Ben)
- End of Week 7
   - Finish user’s hub page (Sarah)
   - Finish the information page (Ben)
   - Work on the email logic (Jen)
   - Bug fixing and documentation (Everyone)
- End of Week 9
   - Work on and Polish report (Everyone)
   - Bug fixing and documentation (Everyone)
- End of Finals week
   - Have deployed product be tested and observe any possible iterations for developers to come
   - Final report done

## Check-Ins

From this point forward, we would like to have meet-ups with both Dr. Ventura and Dr. Yost bi-weekly on Monday afternoons, around 4 PM (Week 6, 8, 10). This is to keep our advisors up to date with the work that we have done and to establish a nice sprint timeline.

