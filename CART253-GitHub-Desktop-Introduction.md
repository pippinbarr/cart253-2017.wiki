## Introduction

In CART253 we use _GitHub_ to keep control of the files we use in programming. The main point of using _GitHub_ and thus _Git_ is that it allows us to

- Submit our assignments easily
- Keep our files backed up in the cloud (on github.com)
- Go back to a previous version of our work if we make a horrible mistake
- Have our work be open source and publicly available
- Track the progress of a project step by step over time
- (Collaborate successfully with other in larger projects - though this is not something we'll be doing in CART253)

## The basic idea

0. [GitHub](http://www.github.com/) allows us to have cloud-based _git repositories_. 
0. A git repository is basically just a folder containing all the files for a project, except that the _git_ part allows us to _track and save our changes_ to the files as we make them. 
0. Importantly, when we use GitHub we have a _local_ git repository on the computer we're actually using (on its hard-drive) and a _remote_ git repository on GitHub that we synchronise that with.
0. When we make a _change_ to something in our project folder (add a file, edit a file, change a filename, delete a file, etc.), _git notices_ and allows us to _commit_ the changes to our repository.
0. When we _commit_ changes, we're basically taking a snapshot of the project in its current state and saving it for later. This means we can go back to it if we need to, for example. We might never go back to it, but it will always be there as a record of our progress.
0. When we commit, we write a _commit message_ that explains what we changes/added/deleted/etc. This is so that we can _understand_ the progress we're making with our project.
0. Finally, whenever we want to get our _local_ repository to sync up with our _remote_ repository on GitHub we _push_ our repository to upload it to the cloud
0. Once _pushed_, our _remote_ repository online will be the same as our _local_ repository on our computer!

## Get a GitHub account

0. Go to http://www.github.com
0. Click on 'Sign up' at the top right
0. Go through the signing up process
0. Log in if you aren't already

## Get the GitHub Education Pack

GitHub provides a bunch of free stuff for students, worth having.

0. Go to http://education.github.com
0. Click on 'Get the pack'
0. Go through the process

## Set up GitHub Desktop

0. ([Download GitHub Desktop](https://desktop.github.com/) if you're working on your own computer.)
0. Open GitHub Desktop
0. Follow the instructions to sign in with your GitHub account
0. Ignore the Tutorial prompts for now (or do the tutorial if you want to before continuing)

__Note!__ Because CDA deletes local files each night, you will likely need to login to GitHub Desktop each day you use it.

## Set up your CART253 repository

Your CART253 repository will be the folder containing all your work for the course, including exercises, the mid-term project, and the final project.

0. In GitHub Desktop go to `File > New Repository`
0. For the _name_ of the repository type in `cart253` (a sensible name, I think you'll agree)
0. For the _local path_ of the repository you can choose anywhere you like, but the Desktop is probably the easiest (__Note!__ If you're using your own computer, save the repository wherever you want to that makes sense and you can find easily.)
0. Tick the "Initialize this repository with a README"
0. Under "Git Ignore" select `Processing` (this gives Git a set of files to ignore when maintaining your repository, like giant application files)
0. Under "License" select whatever you want
0. Click "Create Repository"!

You now have

0. A folder on your Desktop called `cart253` with one file in it called `README.md`
0. A repository listed in your GitHub Desktop application called `cart253`

You will do all your work inside that folder, and you will use the repository listed in GitHub Desktop to _commit_ and _push_ your work.

## Publishing your CART253 repository

Right now your `cart253` repository _only exists on the local computer_. We want it to also exist on GitHub so that we are backing it up in the cloud (and so other people can see it and share in your amazing programming). To make it available on GitHub we have to "publish" it - we only have to do this _once_ when we make a new repository, so just once for this course!

0. In GitHub Desktop, click on "Publish repository" at the top of the window
0. Leave the name as `cart253`
0. Add a description to the "Description" field that _includes your full name_, e.g. "Pippin Barr's CART253 repository!"
0. _Deselect_ "Keep this code private" because we want the code to be _public_
0. You don't need an "Organization", so ignore that
0. Click on "Publish Repository"
0. You'll see some stuff happening in the GitHub Desktop interface and eventually it will go back to normal
0. Go to http://www.github.com/yourusername/ to see your account page on the site
0. Click on the "Repositories" link at the top
0. Now you'll see your beautiful `cart253` repository listed, click it
0. Now you can see the GitHub version of your repository, including your `README.md` file!

## CDA deletes everything

Because CDA deletes all local files on computers every night, it will _delete_ the `cart253` folder on your desktop each night. 

However, this is fine! You just need to make sure yo _commit_ your work each time you make an important change and  definitely at the end of your time in a CDA lab, and then _push_ your work to the remote repository on GitHub. That way, when you come back to work, you will be able to get your repository back and get back to work.

Let's look at that now...

## Working, committing, and pushing

Again, the basic idea behind using Git (via GitHub and GitHub Desktop) is to keep track of your work as you do it. The simplest workflow involved is something like this:

0. You make some _changes_ to a project in your local `cart253` folder (repository) that are important enough to save in the repository. This might be because you got something working, you added a new project to the repository, because you're stopping work for the day, or you just feel like it.
0. You _commit_ these changes to the _local_ `cart253` repository on your computer using GitHub Desktop, with a _commit message_ like "Avatar now bounces off the walls". This stores this newest version of the project in the repository.
0. You _push_ these changes to the _remote_ repository on github.com using GitHub Desktop. This makes sure your newest version is also safe in the "cloud" (and can be seen by your collaborators if you had them). You can _push_ after multiple commits or at the end of the day if you want, but __DO NOT FORGET TO PUSH__.

So basically you develop a rhythm of doing a chunk of work, _committing_ and _pushing_ it, doing another chunk of work, committing and pushing it, and so on. If nothing else, this encourages you to think about your work more in terms of well-defined units.

Let's try out the work flow...

### 1. Edit a file...

When you made the `cart253` repository that is on your desktop, a file called `README.md` was created. The `README.md` file is there to explain what your repository is for. As an added bonus, any folder in your project that has a `README.md` in it will automatically display that file in the browser when you navigate to the folder on github.com. 

Let's edit that file...

0. Go into the `cart253` folder on the Desktop
0. Open the `README.md` file inside `cart253` in a text editor of your choosing (_TextEdit_ is fine, I prefer _Atom_, you may prefer something else)
0. Change the `README.md` file by adding some text that describes what your CART253 repository is for. Something like "Welcome to Pippin's CART253 repository!" is fine for now.
  - Note that you can use "Markdown" notation when you write in these Markdown files (with extension `.md`) which enables you to use plain text to generate rich, formatted text. GitHub uses Markdown for its wiki as well (like this very page for example!). See the [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for a quick set of examples.
0. Save the file (`File > Save` or the keyboard shortcut).
0. Now `README.md` is changed and saved _on the computer_.

### 2. Commit a file

Now that we've made a change to a file (the only file!) in our project, GitHub Desktop will have _noticed_ the change for us and we can _commit_ (essentially "save") the changed version into our repository.

0. If it's not already open, open GitHub Desktop and make sure your `cart253` repository is selected from the drop-down menu in the top left.
0. Notice that in the left panel the header _Changes_ is highlighted, then it says "1 changed file", and below that it lists the file that was changes, which is `README.md`.
0. If you select `README.md` in that list, it shows you what the change is in the right-hand panel. It highlights things you've _added_ to the file in green, and things you've _removed_ from the file in red. It includes line numbers.
0. We want to _commit_ this change to our repository, so we need a _commit message_. At the bottom left we add a _summary_ of our changes (perhaps "Added description of repository" in this case) and maybe a longer _description_ below it if we did something complicated.
0. Now we've written our commit message we can click click "Commit to master". This stores the changes in our _local_ repository. (The word "master" here refers to the "main" version of your project as opposed to other "branches" - we're not going to worry about branches in this class.)
0. So now the file is saved in the _folder_ on the computer called `cart253` _and_ in our _local repository_ on the computer.
0. Notice that GitHub Desktop now says "0 changed files" because the local repository is up to date.

### 3. Push to the remote repository

In order to keep our _remote_ repository on github.com up to date with our _local_ repository (on our computer) we need to _push_ our local changes. Doing this is embarrassingly simple.

1. Click "Push origin" at the top of the GitHub Desktop interface. You'll see that button display that it is uploading files. That's it.
1. Just to prove it worked, go to see your repository on github.com (remember you can navigate there via the interface or go straight to http://www.github.com/yourusername/cart253). Or just reload the page if you're already there.
1. Confirm that the `README.md` displayed at the bottom of the main page of your repository reflects the changes you just _pushed_. 
1. Now the file is saved in the `cart253` folder on the _computer_, in the `cart253` _local repository_, _and_ in the `cart253` _remote repository_.

__Note!__ Don't forget it is _so_ important on CDA computers to _push_ your work before leaving so you don't lose it when it is deleted from the CDA computer at night.  

If you can't commit and push your work from a CDA computer for some reason, make sure to ZIP the folder of the repository you're working with and save it somewhere like a USB drive, DropBox, Google Drive, your network home, etc. To resume working on it you can copy it back onto the CDA computer, unzip it, open GitHub Desktop, sign in, then choose `File > Add Local Repository` and select the folder. GitHub Desktop will recognise the folder as your repository and you can work as usual from there.

### Summary

That's the basic working method with github.com and GitHub Desktop!

1. You make _changes_ to your project and save them.
1. You _commit_ the changes to your local repository using GitHub Desktop with a _commit message_.
1. You _push_ the changes to your remote repository on github.com using GitHub Desktop.

## Getting back to work on a CDA machine

Because the CDA deletes local files, when you come back to a CDA computer your `cart253` folder on the desktop will be _gone_. Not to worry, you can get it back easily by starting work this way:

0. Open GitHub Desktop and sign in when it asks you to
0. Select `File > Clone Repository` (_cloning_ a repository is when you _download it_ from a remote repository to a local repository - basically getting it back from the cloud)
0. Either put in the URL of your _remote_ repository on GitHub, like `http://www.github.com/yourusername/cart253`, _or_ just `yourusername/cart253`
0. For the "Local Path" just choose the Desktop again
0. Click "Clone"
0. Now you have the familiar setup: a `cart253` folder on the Desktop and a `cart253` repository listed in GitHub Desktop that you can _commit_ and _push_ with

## Using your own computer

Because your own computer does _not_ just delete all your files every night (unless you're unlucky), you can actually store your `cart253` folder where you want and it won't vanish from there and won't vanish from GitHub Desktop so you don't need to clone it each day. Basically your life is easier.