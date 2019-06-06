
# Setting up

 - Use [create-react-app](https://github.com/facebook/create-react-app) to setup your React project
 - Override create-react-app webpack configs without ejecting using [react-rewired](https://github.com/timarney/react-app-rewired).
> If you really need to customize the webpack configs, use the [eject script](https://facebook.github.io/create-react-app/docs/available-scripts#npm-run-eject)
 - Use Apollo for API Integration ([apollo-link-rest](https://www.apollographql.com/docs/link/links/rest/)) & State management ([apollo-link-state](https://www.apollographql.com/docs/link/links/state/))
 - Proposed File structure with Apollo client:
```
my-app
|── README.md
├── node_modules
├── package.json
├── .gitignore
├── public
│   ├── favicon.ico
│   ├── index.html
│   └── manifest.json
└── src
    ├── App.css
    ├── App.js
    ├── App.test.js
    ├── index.css
    ├── index.js
    ├── routes.js <-- Root Routes of the app
    ├── index.js
    ├── logo.svg
    ├── serviceWorker.js
    ├── assets
    │   ├── fonts
    │   ├── icons
    │   └── images
    ├── lib
    │   └── api <-- stores api queries & mutations
    │   └── components
    │   │   ├── Button
    │   │   │    ├── index.js
    │   │   │    └── index.scss <-- will be the default style of Button component
    │   │   └── Input
    │   │        ├── index.js
    │   │        └── index.scss <-- will be the default style of Input component
    │   ├── store
    │   │   ├── defaults.js  <-- default values of the global state of apollo-link-state
    │   │   ├── mutation.js  <-- mutations for dispatching changes in the global state
    │   │   ├── queries.js   <-- queries for fetching data from the global state
    │   │   └── resolvers.js <-- resolves/updates the data in the global state when mutated
    │   └── hooks
    │   │   └── useForm.js <-- custom react hook
    │   └── styles
    │       └── commons.scss
    │       └── variables.scss
    ├── utils
    │   ├── helpers.js <-- any helper functions/variables
    │   └── strings.js <-- all strings / labels / words being used in the app
    └──  containers
        └── app <-- the main app
        │   ├── index.js <-- contains the route of the app
        │   ├── layout <-- wraps the modules with the layout
        │   │    ├── index.js 
        │   │    ├── index.scss
        │   │    ├── Footer.js
        │   │    ├── Footer.scss
        │   │    ├── Header.js
        │   │    └── Header.scss
        │   ├── module <-- per page of the app
        │   │    ├── dashboard
        │   │    │    ├── index.js
        │   │    │    └── index.scss
        │   │    └── profile
        │   │         ├── index.js
        │   │         └── index.scss
        └── login <-- login has it's own layout so it's a separate container from the app
            ├── index.js
            └──  layout
                 ├── index.js
                 ├── index.scss
                 ├── Footer.js
                 ├── Footer.scss
                 ├── Header.js
                 └── Header.scss


```
 - Use aliases to `import` certain modules easily, eliminating the use of relative paths
```
/* config-override.js */

const { addWebpackAlias } = require('customize-cra')

module.exports = override(
  addWebpackAlias({
    "package": path.resolve(__dirname, "package.json"),
    "assets": path.resolve(__dirname, "src/assets"),
    "utils": path.resolve(__dirname, "src/utils"),
    "lib": path.resolve(__dirname, "src/lib"),
    "module": path.resolve(__dirname, "src/containers/app/module"),
  })
);
```
So that instead of using relative path:
```
import helpers from '../../../utils/helpers`
```
You can import it easily like this
```
import Button from 'utils/helpers'
```

 
# Creating Components
 - Use **PascalCase** for naming.  `Button` `SearchInput` `GameCarousel`
 - Create a folder with your desired component name. Inside it, create an `index.js` & `index.scss`:
```
└── components
    └── SearchInput
         ├── index.js
         └── index.scss <-- will be the default style of Button component
```
Inside the `index.js`:
```
import React from 'react'
import './index.scss

const SearchInput = (props) => (
  <input {...props} className={props.className || defaultStyle} />
)

/* input will accept any props you pass to SearchInput */
/* It will have its own defulat style unless you pass a className props to override it */

export default SearchInput
```
Calling your component:
```
import SearchInput from 'lib/components/SearchInput'

return (
  <SearchInput />
)
```

# Handling Texts

This is a proposed way to handle all texts used in the app as labels or descriptions.

For example there's a button with login value
```
<Button> LogIn </Button>
```
And there's a description in the login page:
```
<label> Log In </label>
```

These 2 texts are the same words but in different format. To Fix this, we propose to use a global variable and use it for all text usage in the app:
```
/* src/utils/strings.js */
const strings = {
  log_in: 'Log In',
  login: 'Login',

  confirmLogout: 'Are you sure you want to logout?',
  
  yes: 'Yes',
  no: 'No',
  done: 'Done',
  cancel: 'Cancel',
}
export default strings
```

Usage:
```
import strings from 'utils/strings'
<Button> {strings.log_in} </Button>

<label> {strings.log_in} </label>

<p> {strings.confirmLogout} </p>
```

Any request to change a text in the app, we'll only have to update the `src/utils/strings.js`


# SVGs

Use React 16 feature to render SVG as a component:
```
import { ReactComponent as Logo } from 'assets/images/logo.svg'


/* usage */
<Logo />

/* you can pass props like className */
<Logo className="custom-style" />

```


# Using Sub components

There are times that you are creating a lot of components and it's all kinda the same, or repeating. And you feel that you can still group these components into one.

For example you have a `Logo`, `InvertedLogo`, `ProfileIcon` components:

Logo.js
```
import React from 'react'
import { ReactComponent as Logo } from 'assets/images/logo.svg'

const Logo = () => <Logo />

export default Logo
```
InvertedLogo.js
```
import React from 'react'
import { ReactComponent as InvertedLogo } from 'assets/images/inverted_logo.svg'

const InvertedLogo = () => <InvertedLogo />

export default InvertedLogo
```
ProfileIcon.js
```
import React from 'react'
import { ReactComponent as ProfileIcon } from 'assets/images/profile_icon.svg'

const ProfileIcon = () => <ProfileIcon />

export default ProfileIcon
```

We can merge these three components into one component by making them into **Sub Components**.

Create a new component called `Images`

```
/* src/lib/components/Images/index.js */

import React from 'react'

import { ReactComponent as Logo } from 'assets/images/logo.svg'
import { ReactComponent as InvertedLogo } from 'assets/images/inverted_logo.svg'
import { ReactComponent as ProfileIcon } from 'assets/images/profile_icon.svg'

class Images extends React.PureComponent {
  static Logo = Logo
  static InvertedLogo = InvertedLogo
  static ProfileIcon = ProfileIcon

  render () {
    return null
  }
}

export default Images
```

Usage: 

```
 return (
   <Images.Logo />            <-- renders the logo.svg
   <Images.InvertedLogo />    <-- renders the inverted_logo.svg
   <Images.ProfileIcon className="custom-style" />   <-- you can still pass props
   <Images />   <-- will render nothing but will not return an error
 )
```

# Component Types
What type of components to be used?
 
 - Use **Stateless Components** for something that doesn't need the `state` and `lifecycles`. This will be mostly used when creating components

```
import React from 'react'

const YourComponent = () => ()
```

 - Use **Pure Component** when you need the `state` but doesn't require the component to re-render everytime there are changes in its props. Or you don't need `componentWillReceiveProps()`.

```
import React, { PureComponent } from 'react'

class YourComponent extends PureComponent {
 state = {}

 componentDidMount () {
   ....
 }
}
```

- Use **Component** when you use the `state` and its `lifecycles`
```
import React, { Component } from 'react'

class YourComponent extends Component {
 state = {}

 componentDidMount () {
   ....
 }

 componentWillReceiveProps (nextProps){
   ...
 }
}
```

# React Hooks

Reusing the state
```
import { useState } from 'react'

const useForm = () => {
  const [inputs, setInputs] = useState({})
  const [errors, setErrors] = useState({})
  const [isSubmitting, setIsSubmitting] = useState(false)

  return {
    inputs,
    errors,
    isSubmitting,
    setInputs,
    setErrors,
    setIsSubmitting,
  }
}
```
 . . . to be continued . . .