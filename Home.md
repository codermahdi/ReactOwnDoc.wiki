**## React Installation Guide line**
* Install Latest Vite First
`npm create vite@latest`
* Give the project name
* Choose JavaScript + SWC
* The open with VS code 
`code .`
* Install npm from VS terminal - `npm i`
* Run the project with `npm run dev`

**## Class Component, Import/Export, Rendering Component, Props, Using Date Method in React HTML tag**
**## Tailwind Installation and Guide line**
### Install Tailwind CLI
### To Download Full Setup of Tailwind [Click Here](https://github.com/codermahdi/tailwind)
* See `node -v` . If it is not in PC install
`npm init -y`
`npm i -D tailwindcss`
* Install Tailwind CSS IntelliSense Plugin from VS Code (Brad Corn)
* To create tailwind.config.js folder for tailwind configuration `npx tailwindcss init`
* Create "src" [Work Tailwind related task] and "output" [Vanila js will be created automatically]  folder
* create a file "tailwind.css" under src folder and write the following lines
`@tailwind base;`
`@tailwind components;`
`@tailwind utilities;`
* Create a folder ".vscode" in root directory and file under this "settings.json" & write the following object
`{ "css.validate":flase, "tailwindCSS.emmetCompletions" : true }` This will help for codding
* Create a property under package.json file `"scripts" : {"build" : "tailwindcss -i ./src/tailwind.css -o ./output/tailwind.css -W"}`
* link a file in index.html `href="./output/tailwinds.css"` after running build command
* run `npm run build`
### Tailwind Utility-First Design Approach
 
## Using "this" in JavaScript & React







