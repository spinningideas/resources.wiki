# React JS Application Folder structure

There are a number of approaches to structuring the folders within a React JS application. Below is one approach that allows clear convention and organization.

## Architecture

![](https://github.com/spinningideas/architecture/blob/master/ReactArchitecture.png)

- https://github.com/spinningideas/architecture/blob/master/ReactArchitecture.pdf

## Routing

One of the starting points in the application is the router which controls the loading of pages and overall application flow from user/client perspective. This folder encapsulates the router and references to pages and rules around route parameters.

See: https://github.com/remix-run/react-router

### Example

Keep a consistent name between the page and the route:

```
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="about" element={<About />} />
  <Route path="sign-in" element={<SignIn />} />
</Routes>
```

## Pages

Pages are the top level components that are routed to by the main router. They are components themselves that leverage other components to compose the page and work surface as a whole. Pages form the primary building block of an application and differently from the other components, are very strictly scoped (and own specific URL path similar to an API controller owning a route segment). Instead of having a single page application this approach breaks apart the application into an "MPA" or Many Page Application.

### Example:

<pre>
pages
├── home.tsx
├── about.tsx
├── signin.tsx
</pre>

For the home and about it's fairly simple, a page is supposed to be the result of the composition of other components, which have proper tests, so create a specific directory for them.

The case is different for the sign in page, which has something specific, a sign-form component put any child components such as the sign in form in the  "main" component folder in a subfolder with the name of the page (sign-in). If the application grows, and the signin-form component will be used in several pages, nothing prevents you from moving it to common.

This approach is powerful because lets you split the code into small chunks, but keeps the architecture well organized and the convention if followed allows reasoning about where to put a component and where one should find it.

## Components

Components folder contains all the components that are used more than one single time in the app including every feature-specific component.

Create subfolders to differentiate between application, page, and common or shared reusable logic. A button is supposed to be used on almost every page of our app, so that goes into "common" directory. The signup-form component is page specific so that goes into a subfolder with that page name.

Suppose you have two different pages for sign-in and sign-up, this component needs to be repeated two times, that’s the reason why is put into the components folder but as a scoped into subfolders by page name within components.

### Examples:

#### common

<pre>
├── components
│   ├── common
│   │   └── button
│   │       ├── button.tsx
│   │       ├── button.stories.tsx
│   │       ├── button.spec.tsx
│   └── signup
│       ├── signup-form.tsx
│       ├── signup-form.spec.tsx
│   └── home
│   │       ├── getstarted.tsx
│   │       ├── getstarted.spec.tsx
</pre>

Some examples of what can be inserted into the common folder:

Notice also that every single component is placed into a proper directory and follow the naming convention.

<pre>
button
├── button.tsx
├── button.stories.tsx
├── button.spec.tsx
└── index.ts
</pre>

Because your app can eventually contain dozens of components, and each of them may have a test or a storybook file, this can become messy. 

Some key points of this folder:

- All the component-related files are in this folder.
- All the exportable modules are put into an index.ts to avoid double name in import.
- All the files are named in kebab-case.

### Questions:

- Where is the button component? -> In the button folder.
- Where are the stories for this button? -> In the button folder.

## Layouts

Layouts are not pages but rather they are components that layout the application page structure to include menuing and header, footer. If need arises for different layouts you can put them all in this folder.

### Example: 

<pre>
layout
├── main.tsx
└── auth.tsx
</pre>

One thing you may notice is the name is not main-layout.tsx but just main, that's because following this reason you would have to rename all the components like table-component.tsx which is weird. Name all the components without the obvious suffix given by the parent directory, and if I need to underline that I'm using a layout I can always use an import alias as well.

``` 
import { Main as MainLayout } from "@/layouts/main.tsx";
``` 

## Contexts, Hooks & Stores

Use kebab-case lower case for all the filenames:

Examples:

<pre>
hooks
├── use-auth.ts
└── use-click-outside.ts
contexts
└── authentication.tsx
</pre>

<pre>
hooks
├── use-users
│   ├── use-users.ts
│   ├── use-users.spec.ts
│   └── index.ts
└── use-click-outside.ts
</pre>

## Utilities

Often the application and pages or components need shared functions for handling currency or dates or processing collections in javascript (eg formatCurrency function that properly formats and adds a dollar sign - put currency formatting in currency.ts and any date formatting in date.ts)

The utilities folder is the place to put these library functions.

### Example

<pre>
utilities
├── currency.ts
├── dates.ts
└── collections.ts
</pre>

Also, put constants in a single file to encapsulate them into a specific file.

```
// @/constants/index.ts
export const SUPPORT_EMAILADDRESS = "support@email.com";
export const SUPPORT_USERNAME = "Support";

// And use them
import { SUPPORT_EMAILADDRESS , SUPPORT_USERNAME } from "@/constants";
```

## Styling (CSS, Fonts, Colors)

Put global styles into a "styling" folder. You can put theming here as well. This folder is meant to encapsulate all the things that involve the CSS and styling of the application including font faces and any third party libraries.

See UI Kits: https://github.com/spinningideas/resources/wiki/React-UI-Toolkits

### Example

#### Application

<pre>
styles
├── index.css
├── colors.css
└── typography.css
</pre>

#### Components

What about CSS for individual components?

<pre>
button
├── button.tsx
├── button.stories.tsx
├── button.styled.tsx
├── button.module.scss
├── button.spec.tsx
└── index.ts
</pre>

If you are using emotion, styled-components, or simply the CSS Modules, put them into the specific component folder, so everything will be optimally packaged.

## Config Files

The config folder avoids root directory pollution with non-relevant files. The config folder should contain Application configuration files like Dockerfiles, Fargate Task Definitions, and so on. 

## See Also

- https://github.com/alan2207/bulletproof-react/tree/master/src
- https://blog.usejournal.com/folder-structure-in-react-apps-c2ae8974d21f
- https://medium.com/front-end-weekly/architecting-react-apps-like-its-2030-3eba0dab18b4