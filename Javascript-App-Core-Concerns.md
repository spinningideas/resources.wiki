
Below are some essential things to keep in mind when building a new project or enhancing the functionality of any large scale application with references to React based libraries for examples within a given item.

- [React JS App Notes](https://github.com/spinningideas/resources/wiki/React-JS)
- [Front End Frameworks](https://github.com/spinningideas/resources/wiki/Front-End-Frameworks)

## 1. Project Folder Structure

There are many ways to structure projects and thus its key to project success to have a very clear get of guidelines that is intuitive to keep files organized and aid the team in effectively navigating through files as the project grows bigger.

[See More](https://github.com/spinningideas/resources/wiki/JavaScript-App-Folder-Structure)

## 2. State Management

Having a means to manage state at the top level of the application as well as down into pages and components is very important for any large scale application.

Although, there are many options but Redux is still a very good and safe option to consider for large scale projects Redux ecosystem is also rich enough to cover most of your use-cases. Some libraries:

- redux-persist : For persisting data locally
- redux-thunk : For asynchronous operations
- reselect : Selector library to optimize your store access
- react-redux : Integration with React
- redux-toolkit - a lot less verbose and clean

## 3. Routing

React Doesn’t provide an official library for routing on the client-side. But react-router-dom is by far the go-to choice for most projects.
react-router-dom

Also, there are some helper libraries that go well with your react-router ecosystem.

history : Keep track of the history of navigated pages
connected-react-router : Helps to connect your route with the redux state.

## 4. Multiple Environment

Any large project will have multiple environments and you as a developer should know how to handle it. There can be multiple environments such as:

- development
- staging
- production

You should maintain separate environment files for that. You can add .env .env.development , .env.staging etc files for this purpose.

## 5. Form Handling

Forms are essential parts of almost any kind of web application and handling them manually in a clean way can be tricky.
For enterprise-level applications, you can go with popular libraries like:

- formik
- react-hook-form

They will take care of most of the boilerplate logic out of your component and provide validation and other cool features. 

##  6. Styling

You can use plain old css for your component, but in this modern age, you should use a sass setup for better styling.

- node-sass

##  7. UI Kit/ Library

If you are designing all of your components by hand then it’s not required. But it's not the case most of the time. So you should choose your component library wisely.

- Material UI
- Semantic UI
- Ant Design

These are some of the options you should look out for. Also for some specific use-cases, you can choose other libraries like react-loader-spinner or react-spinner for loading animation. Or for the table react-table can be a powerful option to consider.

##  8. API Integrations/HTTP Calls

Fetching data from the remote server is one of the most common tasks for dynamic react applications. 

- axios
- react-query - more powerful library provides caching out of the box

##  9. Documentation

For large projects documentation is very important. The documentation can be for the project itself or can be for components and styles or can be coding standards

### Coding Standards

https://github.com/spinningideas/resources/wiki/Coding-Standards#javascript

### UI Level

There are many libraries out there but a couple good options are:

- react-styleguidist
- [storybook](https://storybook.js.org/docs/react/get-started/introduction)

##  10. Multi-Language Support

If you have needs to support non-english speaking user base then you need to add multi-language support. It’s better to add it at the beginning of your project.

The best option is to use react-i18next and i18next library.

##  11. Animation Library

Animation helps to look your application more responsive and fun to use. The proper amount of animation can make a big difference.
But don’t overdo it! You can create your own animations or use powerful libraries like react-awesome-reveal , react-spring or react-transition-group .

##  12. EsLint and Prettier

For large-scale projects getting all the developers to follow a consistent style of code can be tricky. You can take the help of two awesome libraries eslint and prettier.

- EsLint - works as a linter and static type checker for your project
- Prettier - helps to achieve consistent styling and spacing etc.

##  14. Typescript

Having a typescript setup can largely boost your and your team's productivity.
It can take some time to get used to but for large projects, it’s a great investment. It can save a large amount of time in the future.
Even if you are working on a javascript project now you can add typescript incrementally to your project as typescript is a superset of javascript.

##  15. Analytics

For enterprise applications analytics is one of the most important parts. You can track who is using and how they are using your application

- react-ga - Official implementation for google analytics for react

##  16. Testing

Having a certain amount of test coverage for your application is very important.
You should have a proper testing environment setup. You get that automatically with create-react-app . The most required libraries for me are
react-testing-library : For testing react components

- jest - For javascript unit testing
- cypress - End to End testing

##  17. React/Redux Dev Tools

Its really helpful to have development tools that can help you to debug your application faster and make the developer experience that much better.

Some useful tools:

- [react-developer-tools](https://chrome.google.com/webstore/detail/react-developer-tools)
- https://www.npmjs.com/package/react-devtools
- redux-devtools - get the most out of any react-redux-based project.
- useredux-toolkit - can setup redux toolset for you

## 18. Shared Utilities

For any project, we need smaller chunks of shared logic for things like date handling or string formatting and thus can leverage external libraries via adapters in utility library functions. Some external libraries are:

date-fns : Date handling

## 19. Containerization/Docker

It’s not an essential part but it’s good to know how to dockerize your react application. You can get some real benefits from that.
Docker offers portability and efficiency. So consider having a docker setup inside your project. You can read the following article to get a view of how to dockerize your react application efficiently

## 20. Build and Continuous Delivery (CICD/dev-ops)

The critical piece of deploying and testing your application every time you deem necessary should be handled by a continuous delivery setup. Setting up and maintaining process early and well will help the overall success of the project.

https://github.com/spinningideas/resources/wiki/CICD



