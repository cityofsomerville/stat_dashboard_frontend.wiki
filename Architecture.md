# Code Architecture

This repository is a static site built entirely in JavaScript. This means it doesn't need a server to run and can be hosted entirely as a collection of static assets (HTML, JS, CSS, and image files). This costs less to run, doesn't go down, and is easier to deploy and maintain, but it works a little differently from a traditional server-side app.

## Code Basics

### Display

The dashboard is primarily a React application. React apps are made up of components, which are small, self-contained chunks of UI that encapsulate their own display logic, custom styling, and behavior. This is a little different from traditional website frontends, where HTML, CSS, and JS all live in separate files. React is free and open-source and is widely used and maintained, with [excellent documentation](https://reactjs.org/docs/getting-started.html) if you are interested in learning more.

### Styling

The dashboard uses [Bootstrap](https://getbootstrap.com) for styling. Bootstrap is a CSS framework that includes a modern-day CSS reset and classes for layout, text, buttons, and other useful UI elements. It is highly customizable, so we have defined a theme to use the city's official colors and fonts. This theme may be updated at any time. Components use Bootstrap by including the `className` attribute on their HTML elements to reference Bootstrap classes. One other major benefit of Bootstrap is that it enables responsive design for mobile devices. The dashboard works pretty well on a phone, thanks to Bootstrap!

### Data Visualization

All charts are generated using D3. The charts use annotated SVG, so data inside is still readable via assistive technology such as screen readers.

### Data

Data for the dashboard is stored on the frontend in [Redux](https://redux.js.org). Redux is a library that allows you to store application data and state in a way that can automatically update the display. It's like a database for the frontend. In addition, many of the components use selectors built with Reselect(). Reselect enables components to retrieve modified subsets of Redux's stored data. For example, in the City Work section, both the "Yesterday" box and the "Work Orders This Week" chart fetch their data from the same Redux source, but they use different selectors. Each component retrieves only the data it needs.

### Build

In order to compile the dashboard from raw code to a completely static website, we use [Gatsby](https://www.gatsbyjs.org). Gatsby handles all the messy work of parsing, compressing, and generating files so that developers can focus on writing code. The good news about Gatsby is that it makes it very easy to add new pages and reuse existing code, plus it has a rich developer ecosystem with helpful plugins and comprehensive tutorials.

### Deploy

This repository is currently set up for automated deployment using Github hooks and npm scripts. This is currently very minimal, but additional CI steps such as testing or lifting could be added as well.

## How It Works

Here's a high-level overview of how the dashboard works:

1. A user visits the dashboard.
2. Their browser requests `index.html` as well as the necessary JS files (for functionality) and CSS files (for visual styling).
3. Once the JS files are loaded, the React application initializes in the user's browser and renders the dashboard.
4. When the dashboard renders, the components that need external data (charts, top statistics, etc.) request this data directly from Socrata. This happens asynchronously, so you may see an empty "loading" state when the page first loads.
5. Once Socrata's data comes back to the application, it is immediately stored as-is in Redux's store.
6. As soon as the Redux store is updated, the components that require data from the store immediately re-render to reflect the new data. Charts and figures update to display the new data.
