# Making Code Changes

If you need to make changes to the code beyond cosmetics (copy, etc.), you will need to develop on your local machine. This enables you to see changes quickly and easily, and prevents any potential bugs from making it to the live site. 

First, make sure you're set up for development. You will need to use the command line for a few tasks. On a [Mac](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac) or [Linux](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview), the app to do this is called Terminal; on Windows, it's [the command prompt](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands). 

You will also need to use Git to move the code from your machine onto Github. Git is an open-source SCM tool that can be used with multiple different providers. If you are new to Git and Github, I recommend going through the [Github tutorials](https://guides.github.com).

1. Ensure you have [Node](https://nodejs.org/en/download/) and [Git](https://git-scm.com/) installed on your machine.

2. Clone this repo:

```
git clone git@github.com:cityofsomerville/stat_dashboard_frontend.git
cd stat_dashboard_frontend
```

3. Install NPM dependencies:

```
npm install
```

4. Run local development server:

```
npm run start
```

5. View your local copy of the site at http://localhost:8000.

## Edit

- To change category display names (such as for public safety), modify the file [CategoryNames.js](https://github.com/cityofsomerville/stat_dashboard_frontend/edit/master/src/data/CategoryNames.js).