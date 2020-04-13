# Getting Started

stat_dashboard_frontend contains all the code used to display the UI (user interface) of the SomerStat Daily Dashboard. It's a static website, meaning it doesn't need to run on a server -- instead, it is able to pull data directly from the Socrata API. None of the data is stored in this actual repository itself, which means it only needs to be modified or re-deployed for cosmetic changes such as text or colors.

stat_dashboard_frontend is built to be accessible and mobile-friendly. Many elements (such as category names and time windows) are configurable, but for the most part, it's intended to be "set it and forget it." 

The project is built entirely with free, open-source technology, and it's also open-source itself! This means anyone with a Github account can suggest changes, report issues, or modify code (with the approval of project administrators of course). Changes can be made either locally on your own computer, or online within the Github web interface. Deployment is designed to be entirely automatic.

## Technology

stat_dashboard_frontend is built entirely with JavaScript. It uses React for rendering and Gatsby for builds. [React](https://reactjs.org/) is a JavaScript library with similar syntax to HTML, fairly accessible to beginners and used by many large software companies. [Gatsby](https://www.gatsbyjs.org/) is a static site generator which compiles and minifies code down to static files for easy deployment. Gatsby makes it very easy to add new pages to the site.

To handle the underlying data structures, this project uses Redux. Redux enables us to query and store large amounts of data asynchronously, so different parts of the page can display as soon as their data loads. It also makes it easy to change how the page looks in response to user actions (such as clicking a button or switching between different tabs). While Redux is a very powerful library, it can be somewhat complex for beginners to master. If you are looking to learn more about how it works, we strongly recommend [this free video course](https://egghead.io/courses/getting-started-with-redux) by Redux creator Dan Abramov.

The project uses some Redux helper libraries as well: [react-redux](https://react-redux.js.org/) to pass data into React, [reselect](https://github.com/reduxjs/reselect) to query and mutate raw datasets for display in different components, and [redux-thunk](https://github.com/reduxjs/redux-thunk) to handle asynchronous actions.

### Design

Inspired by the design of the original SomerStat Daily Dashboard, this project presents aggregate charts alongside maps showing ticket or event locations. Although different city departments store data using different structures, the dashboard attempts to standardize this data in order to re-use familiar UI elements. The maps use [Leaflet](https://leafletjs.com/), a free open-source mapping library. The charts are built using [D3](https://d3js.org/) and are screen reader accessible.

Layout is handled by [Bootstrap 4](https://getbootstrap.com/docs/4.4/layout/overview/). Bootstrap is a CSS framework for building mobile-responsive websites using generic reusable components. Although there are a few areas of custom CSS, most styling is accomplished just through Bootstrap's class names. We recommend using Bootstrap classes as much as possible for styling, since it makes the code much easier to maintain and upgrade.

