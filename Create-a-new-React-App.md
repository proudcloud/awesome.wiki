There's also a medium version in [Proudcloud Dispatch Blog](https://medium.com/proudcloud-dispatch/set-up-react-stack-with-webpack-3e510fb68ea8)

# Setup

Create project directory
```
mkdir projectName && cd projectName
```

 Initialize project with yarn:
```
yarn init
```
 Install React:
```
yarn add react react-dom
```

 Install Webpack (as devDependencies):
```
yarn add webpack webpack-dev-server webpack-cli -D
```

Install babel (as devDependencies):
```
yarn add babel-cli babel-loader babel-preset-env babel-preset-react -D
```

Create and configure babel:
```
touch .babelrc
```

Edit .babelrc file. Put the following:
```
// inside .babelrc
{
 "presets": ["env", "react"]
}
```

Follow this structure for your project:
( **This is just a Suggested structure** , _you can still create your own_ )

 - **Entry point** : will be `index.js` in `./src` directory.

 - **Output** : will be a generated js file in /build/ directory.

```
- build/
   - index.html
- src/
   - index.js
- webpack.config.js
```

# Configuration

Set-up webpack:

```
// inside webpack.config.js

const path = require('path')
const webpack = require('webpack')
module.exports = { 
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'build'),
    filename: 'index.bundle.js'
  },  
  mode: 'development',
  devtool: 'inline-source-map',
  devServer: {
    contentBase: './build',
    port: 3003
  },  
  module: {
    rules: [
      {test: /\.js$/, exclude: /node_modules/, use: 'babel-loader'}  
    ]   
  }
}
```

Set up entry point’s index.html:

```
<!-- inside /build/index.html -->

<!DOCTYPE html>
<html lang="en">
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0" charset="utf-8">
    <title>Your Project Name</title>
  </head>
  
  <body>
    <div id='root'></div>
  </body>
  <script src="./index.bundle.js"></script>
</html>
```

Set up entry point (`index.js`):
```
// inside ./src/index.js

import React from 'react'
import {render} from 'react-dom'
const App = () => {
 return <div>
  <h1>React App Running!</h1>
 </div>
}
render(
 <App/>,
 document.getElementById('root')
)
```

Add scripts:

```
"license": "MIT",
"scripts": {
  "start": "webpack-dev-server --open",
  "build": "npm run clean && npm run compile",
  "clean": "rm -rf ./build/index.bundle.js",
  "compile": "NODE_ENV=production webpack --config ./webpack.config.js --progress"
},
```

-----------------------------------------------------------------------------------------

# Development
```
yarn start
```

# Production / Staging
Build our bundle js.
```
yarn build
```
After building, we can now upload the entry html file and the generated bundle js file inside `/build`
```
- build
   
   - index.html
   - index.bundle.js
```

-----------------------------------------------------------------------------------------



