# Code Changes

If you need to make changes to the code beyond cosmetics (copy, etc.), you will need to develop on your local machine. This enables you to see changes quickly and easily, and prevents any potential bugs from making it to the live site. 

## Developing Locally

First, make sure you're set up for development. You will need to use the command line for a few tasks. On a [Mac](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac) or [Linux](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview), the app to do this is called Terminal; on Windows, it's [the command prompt](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands). 

You will also need to use [Git](https://git-scm.com/) to move the code from your machine onto Github. Git is an open-source VCS tool that can be used with multiple different providers. If you are new to Git and Github, I recommend going through the [Github tutorials](https://guides.github.com) to get a feel for how it works and what it does. The [Git handbook](https://guides.github.com/introduction/git-handbook/) is a good place to start.

You can either use Git from the command line, or use [Github's desktop app](https://desktop.github.com) which is easier to use if you're new to Git. Once you are comfortable using Git and the command line, you are ready to get started making code changes.

1. Ensure you have [Node](https://nodejs.org/en/download/) installed on your machine.

2. Clone this repo by entering the following commands into your terminal:

```
git clone git@github.com:cityofsomerville/stat_dashboard_frontend.git
cd stat_dashboard_frontend
```

3. Install NPM dependencies:

```
npm install
```

4. Run the dashboard on a local development server:

```
npm run start
```

5. View your local copy of the site in your browser at http://localhost:8000. 

## Editing

This local version of the dashboard reflects the code that is currently on your machine in the stat_dashboard_frontend folder. If you make changes to any of the files in this folder, the changes will show up automatically in your browser. These changes won't be pushed live until you commit your code, push it to Github, open a pull request, and merge the pull request into the master branch.

### Adding New Pages

It's easy to add new pages to the dashboard site thanks to Gatsby's site-generating capabilities. Consult the [Gatsby documentation](https://www.gatsbyjs.com/tutorial/part-one/) for details on how to do this.

### Adding New Packages

This project uses npm for package management, which enables you to easily install new open-source packages into the project from the command line. For more information on how to use npm, consult the [npm documentation](https://docs.npmjs.com) or this [beginner's tutorial](https://nodesource.com/blog/an-absolute-beginners-guide-to-using-npm/).

### Scripting

In addition to package management, npm enables us to write short scripts to run from the command line to help with things like builds. These are somewhat easier to use than shell scripts or makefiles. You can find all the existing npm scripts in [package.json](https://github.com/cityofsomerville/stat_dashboard_frontend/blob/master/package.json) within the `scripts` section. 

### Stopping the Development Server

The local dev server you started with `npm run start` will run until you explicitly tell it to stop. To stop it, press Ctrl-C in the terminal window where you started it.

### Bugs

If there are any bugs or issues with your code, you should get an error screen in your browser, or an error message in the running process in your terminal. You can also open the developer console in your browser (press Cmd-Shift-I or Ctrl-Shift-I to toggle the developer console on and off in most browsers) to see additional information, log messages, and any warnings.

If you get an error message, don't worry -- the messages you get are usually pretty helpful at pointing out exactly what you need to fix. If you're not sure what a particular error message means, try googling it. It's likely that other people have had the same error as you.

## Committing and Pushing Code

Once you are satisfied with your local changes, it's time to push them up to Github. Check out Github's excellent [documentation on branching and pull requests](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/proposing-changes-to-your-work-with-pull-requests) for more details on how to do this.
