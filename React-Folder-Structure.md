# React Application Folder structure

There are a number of approaches to structuring the folders within a React JS application. Below is one approach that allows clear convention and organization.


## Components

Components folder contains all the components that are used more than one single time in the app including every feature-specific component.

Create subfolders to differentiate between global, page, and scoped reusable logic. A button is supposed to be used on almost every page of our app, so that goes into "common" directory. The signup-form component is page specific so that goes into a subfolder with that page name.

Well, let’s suppose to have two different pages (more on this later) for sign-in and sign-up, this component needs to be repeated two times, that’s the reason why is put into the components folder but as a scoped into subfolders by page name within components.

### Examples:

#### common

├── components
│   ├── common
│   │   └── button
│   │       ├── button.tsx
│   │       ├── button.stories.tsx
│   │       ├── button.spec.tsx
│   └── signup-form
│       ├── signup-form.tsx
│       ├── signup-form.spec.tsx

Some examples of what can be inserted into the common folder:

Notice also that every single component is placed into a proper directory with a very easy-to-understand naming convention.

button
├── button.tsx
├── button.stories.tsx
├── button.spec.tsx
└── index.ts

That’s because your app can eventually contain dozens of components, and if all of them have a test or a storybook file, this can easily become messy. 

Let’s explore some key points of this folder:

- All the component-related files are in this folder.
-All the exportable modules are put into an index.ts to avoid the awful double name in import.
-All the files are named in kebab-case.

### Questions:

- Where is the button component? -> In the button folder.
- Where are the stories for this button? -> In the button folder.
Oh dear, I need to find the test for this button where I can find it? -> Answer by yourself.

## Pages

Pages are the top level components that are routed to by the main router. They are components too, composed with, well, other components. But differently from the other components, usually are very strictly scoped (in a specific URL path for example).

### Example:

pages
├── home.tsx
├── guestbook.tsx
└── newsletter
    ├── index.ts
    ├── newsletter.tsx
    └── components
        └── newsletter-form
            ├── newsletter-form.tsx
            ├── newsletter-form.spec.tsx
            └── index.ts

For the home and guestbook it's fairly simple, a page is supposed to be the result of the composition of other components, which have proper tests, so I'm not gonna create a specific directory for them.

The case is different for the newsletter page, which has something specific, a newsletter-form component. In this case, I use the approach of creating a nested component folder inside the page folder and act like I'm in the normal components folder, so using the same rules.

This approach is powerful because lets you split the code into small chunks, but keeps the architecture well organized. The newsletter-form component should not be put into the "main" components folder, simply because here is the only place in which is used. If the application grows, and the component will be used in several parts, nothing prevents you from moving it.

Another tip I usually suggest is to keep a consistent name between the page and the route, something like this:

<Route path="/bookings">
  <Route index element={<Bookings />} />
  <Route path="create" element={<CreateBooking />} />
  <Route path=":id" element={<ViewBooking />} />
  <Route path=":id/edit" element={<EditBooking />} />
  <Route path=":id/delete" element={<DeleteBooking />} />
</Route>

## Layouts

Layouts are no pages at all, they are components that layout the application page structure to include menuing and header, footer. If need arises for different layouts you can put them all in this folder as there are n layouts available.

### Exanple: 

layout
├── main.tsx
└── auth.tsx

One thing you may notice is the name is not main-layout.tsx but just main, that's because following this reason you would have to rename all the components like table-component.tsx which is weird. So I name all the components without the obvious suffix given by the parent directory, and if I need to underline that I'm using a layout I can always use an import alias as well.


import { Main as MainLayout } from "@/layouts/main.tsx";

## Contexts, Hooks & Stores

Examples:

hooks
├── use-users.ts
└── use-click-outside.ts
contexts
├── workbench.tsx
└── authentication.tsx

Use kebab-case lower case for all the filenames, so one does not have to worry about which ones are capitalized and which are not. For the testing files, due to the fact, that the custom hooks are few, I would not create a specific folder, but in my opinion, if you want to be very strict. you can do it as well:

hooks
├── use-users
│   ├── use-users.ts
│   ├── use-users.spec.ts
│   └── index.ts
└── use-click-outside.ts

## Utilities

How many times do you create a nice formatCurrency function without knowing where to put it? The utilities folder is coming to your help!

Usually, here I put all the files I use to make code look better, I don’t care if the function is used more than one time or not. Usually, these utilities are fairly few, so until there is a very large number of them, I stick this way.

### Example

utilities
├── format-currency.ts
├── uc-first.ts
└── pluck.ts


### Constants

I see a lot of projects that contain constants in the utils or helpers folder, I prefer to put them into a specific file, giving the user a nice view of what is used as a constant in the app. Most of the time I put only globally scoped constants, so don't put the QUERY_LIMIT constant here if it is used in only one function for a very specific case.

constants
└── index.ts

Also, I usually keep all the constants in a single file. It is no sense to split every constant into a specific file.

// @/constants/index.ts
export const LINKEDIN_FULLNAME = "Renato Pozzi";
export const TWITTER_USERNAME = "@itsrennyman";

// And use them in your app! 👍
import { LINKEDIN_FULLNAME, TWITTER_USERNAME } from "@/constants";

## Styles

Simply put global styles into a styles folder, and your game is done.

### Example

styles
├── index.css
├── colors.css
└── typography.css

What about CSS for my components?

button
├── button.tsx
├── button.stories.tsx
├── button.styled.tsx
├── button.module.scss
├── button.spec.tsx
└── index.ts
If you are using emotion, styled-components, or simply the CSS Modules, put them into the specific component folder, so everything will be optimally packaged.

## Config Files

The config folder should contain Application configuration files like Dockerfiles, Fargate Task Definitions, and so on? The config folder avoids root directory pollution with non-relevant files.


https://medium.com/front-end-weekly/architecting-react-apps-like-its-2030-3eba0dab18b4