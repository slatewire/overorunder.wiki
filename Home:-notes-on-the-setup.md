Welcome to the overorunder wiki!

Setting up projects
once on the machine we need:
need npm and
npm install -g create-react-app


Setup the npm packages for each project
- create-react-app [name]
- npm i react-router-dom - - save (this adds routing to the project)
- npm install react-materialise - - save  (this adds materialise java to the project
- npm install whatwg-fetch --save (for api calls)
npm start will start the server
package.json will have routing and materialise java available

Do CSS and font setup

Optional - download the css and java (for css) and put in folders in the public folder
OR we can link to web based files

In index.html

HEADER
remove standard viewport
font
link the google fonts wanted link given in the font on google fonts
materialize css
link google icon stuff
link css 
including view port stuff
BODY
top of
add jquery (must be first)
add materialise js link

FUTURE: in css use: font-family: 'Varela Round', sans-serif;

Setup the app code and structure

create ‘components’ dir in src (all react components)
App.js/css go into components in own App dir
leave index.css for main css stuff e.g. fonts for everything)
update index.js
change import of App to ‘./components/App/App’;
add: import { BrowserRouter } from ‘react-router-dom’

update render for the browser

ReactDOM.render((
	<BrowserRouter>
		<App />
	</BrowserRouter>
), document…

If you want nom start to work, update the import of logo in App to ../.. to find it

Add to GitHub
(may need to create project in GitHub)
in top project dir
git init
git add .gitignore README.md package.json public src
git commit -m “first commit”
git remote add origin https://github.com/slatewire/overunder.git
git push -u origin master

if origin exist use git remote rm origin

You are now ready to go!!!!