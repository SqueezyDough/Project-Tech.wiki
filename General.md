Welcome to the Project-Tech wiki!

# Table of contents
1. [ Concept description ](#desc)

<a name="desc"></a>
## 1. Concept description
Users can match with other users by looking at their interests, hobbies and the photos, videos and music they share. Profile pictures and other photos containing the users themselves can only be viewed after both users are matched and agree to see each other. Seeing each other is entirely optional. You could start chatting or even plan a date in the physical world without seeing each other beforehand. This concept, as the name suggests, is derived from blind dating.

Users can upload pictures or short video's to their accounts. However, pictures and videos containing faces will remain private until both users agree to see each other. The application will make an API call using face recognition to distinct faces, animals and objects. With this restriction users need te be creative in expressing who they are without exposing how they look.

## User intentions
* Look for a long term relationship wit someone who shares your interests.

## Define user search
* Find a match purely by looking at someones interests and hobbies and what they share. Looks are not important (or not the most important thing at least).

## Define user actions
* Register
* Fill profile for public content (photos, videos, interests and hobbies, cats)
* Fill profile for private content ( no not that private :\ ) 
* Chatting
* Plan (blind) Date
* Recommend to friend

## Define playful user interactions
* Send stories to matched user.

## Moodboard
![](https://github.com/SqueezyDough/Project-Tech/blob/master/lib/upload/BD_Moodboard.png?raw=true)

## Style tile
![](https://github.com/SqueezyDough/Project-Tech/blob/master/lib/upload/BD_Style_tile.png?raw=true)

## Job stories
* When I look for a match, I first want to see the things they like to do instead of seeing how they look, so I can pick someone strictly based on their interests.
* When I have found a match, I want to request , so I...

## Hashing passwords
Passwords should never be stored in the database as plain text. Instead, they should be encrypted. This is done using hashing.

### Salt
Salt basically is a string of some random characters which are added to the plain password string before it gets hashed. Salt is used to protect form brute force attacks and [Rainbow table attacks](https://en.wikipedia.org/wiki/Rainbow_table).

## Sources
### Application structure
* [https://www.sitepoint.com/node-js-mvc-application/](https://www.sitepoint.com/node-js-mvc-application/)
* [https://codeburst.io/writing-a-crud-app-with-node-js-and-mongodb-e0827cbbdafb](https://codeburst.io/writing-a-crud-app-with-node-js-and-mongodb-e0827cbbdafb)

### Template engine (+ research)
* [https://www.npmjs.com/package/express-handlebars](https://www.npmjs.com/package/express-handlebars)
* [http://handlebarsjs.com](http://handlebarsjs.com)
* [https://ejs.co](https://ejs.co)
* [https://pugjs.org/api/getting-started.html](https://pugjs.org/api/getting-started.html)
* [https://webapplog.com/handlebars/](https://webapplog.com/handlebars/)

### Forms
* [https://www.npmjs.com/package/body-parser](https://www.npmjs.com/package/body-parser)

### Database and schemas
* [https://docs.mongodb.com/manual/installation/](https://docs.mongodb.com/manual/installation/)
* [https://docs.atlas.mongodb.com](https://docs.atlas.mongodb.com)
* [https://mongoosejs.com/docs/guide.html](https://mongoosejs.com/docs/guide.html)

#### Validation
* [https://www.npmjs.com/package/mongoose-unique-validator](https://www.npmjs.com/package/mongoose-unique-validator)

#### Security and Authentication
* [http://devsmash.com/blog/password-authentication-with-mongoose-and-bcrypt](http://devsmash.com/blog/password-authentication-with-mongoose-and-bcrypt)
* [https://www.npmjs.com/package/bcrypt](https://www.npmjs.com/package/bcrypt)

### Styling
#### Sass
* [https://sass-lang.com/documentation/](https://sass-lang.com/documentation/)

#### Linter
* [https://stylelint.io/user-guide/cli/](https://stylelint.io/user-guide/cli/)