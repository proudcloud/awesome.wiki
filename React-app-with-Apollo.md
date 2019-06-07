# Why use Apollo for API integration

 - When Apollo fetches data *(e.g. `/v1/profile/`)*. It caches the fetched data.
 - So the second time you make another query of *(e.g. `/v1/profile/`)* , It'll get the data from the cache instead. If it's still hasn't changed.
 - Fetched data from the Apollo can be mapped to props, so that any component that are using it, will re-render everytime there are changes.
 - Apollo client has only 2 API Call types:
   - `Query` - this is the GET method in RESTful.
   - `Mutation` - this is POST, PATCH/PUT, DELETE method in RESTful.

# Set up 

- Use Apollo for API Integration [(apollo-link-rest)](https://www.apollographql.com/docs/link/links/rest/) & State management [(apollo-link-state)](https://www.apollographql.com/docs/link/links/state/)
 - Proposed File structure with Apollo:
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

Read more about [apollo-link-rest](https://www.apollographql.com/docs/link/links/rest/)