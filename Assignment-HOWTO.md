We'll use GitHub as a submission and critique system. Here's how it works:

1. [Get the assignment materials by forking the official repository.](#get-materials)
1. [Get the materials on your own machine by cloning your fork.](#clone-fork)
1. [Connect your local clone back to the official repository.](#connect-local)
1. [Work on the assignment and commit back to the GitHub fork.](#commit-fork)
1. [(Possibly) get updates from your teammate(s).](#update-team)
1. [(Possibly) get changes to the official assignment.](#update-official)
1. [Turn in your assignment by submitting a pull request.](#turn-in)
1. [Peer-review other people's work.](#peer-review)

Here's a diagram of the process (click to embiggen):

<a href="https://github.com/hmc-cs111-fall2015/hmc-cs111-fall2015.github.io/blob/master/workflow.png">
<img width="50%" src="https://github.com/hmc-cs111-fall2015/hmc-cs111-fall2015.github.io/blob/master/workflow.png" />
</a>

The rest of this document contains a more detailed version of these instructions.

<a name="get-materials"></a>
### Get the assignment materials by forking the official repository

1. Go to the assignment's page on GitHub (we'll call this `<official-url>`).
1. At the top right of the page, click the Fork button to fork the repository to your account.

We'll call the fork that lives on GitHub the _GitHub fork_. Think of it as the official version of _your_ work. If it's not on GitHub, it's not official.

<a name="clone-fork"></a>
### Clone your fork to your own machine

1. On your fork's GitHub page, copy the clone URL on the right-hand side of the screen (we'll call this `<fork-url>`).
1. On your own machine, in a directory that will contain your assignment, run:
```
git clone <fork-url>
```
We'll call this directory the _local clone_.

**Warning, these will store your credentials in plaintext on your machine.**  
If you'd like to prevent the need for future authentication, you can run something like the following

```
git clone https://<username>:<password>@github.com/path/to/repo
```

Or if you'd only like to store your username, 

```
git clone https://<username>@github.com/path/to/repo
```

<a name="connect-local"></a>
### Connect your local clone back to the official repository
This step lets you get updates to the original assignment, if necessary. In your local clone directory, run:
```
git remote add upstream <official-url>
```

<a name="commit-fork"></a>
### Work on the assignment and commit back to the GitHub fork
While you're working on the assignment, be sure to commit often. 

This command will commit your changes to the local clone:
```
git commit -m 'an informative log message'
```

If you add a new file, you'll need to add it to the repository:
```
git add <new file>
```

Eventually, you'll need to push the changes from your local clone to your fork on GitHub:
```
git push
```

If you're working in a team, you should always push; it's how you're teammates get your updates. Even if you're working alone, I recommend you _always_ do a push, so everyone has the chance to see your work in progress. 

<a name="update-team"></a>
### (Possibly) get updates from your teammate(s)
To avoid conflicts, make sure your code stays as current with the GitHub fork as possible. To get updates from the GitHub fork to your local clone, run:
```
git pull
```

<a name="update-official"></a>
### (Possibly) get changes to the official assignment
If the assignment changes after it comes out, you can get updates with the [following command](http://www.scholarslab.org/research-and-development/forking-fetching-pushing-pulling/), in your local clone directory:
```
git pull upstream master
```

You'll then need to commit and push back to your GitHub fork.

<a name="turn-in"></a>
### Turn in your assignment by submitting a pull request

1. On GitHub, go to the page for *your* repository.
1. Click on the Pull Request button (it's the green button with two arrows, right above the list of repository files).
1. *Important*: Make sure you're submitting _from_ the correct repository _to_ the correct repository.
  1. On the left-hand side, make sure it's the master for the assignment's repository
  1. On the right-hand side, make sure it's the master for your fork
  1. Click "Create pull request"
  1. Edit the title of the pull request to give it a meaningful name (e.g., your name(s))

You can keep updating your fork after you submit a pull request. All future updates to your GitHub repository (e.g., via pushes) will be tracked by the pull request.


<a name="peer-review"></a>
### Peer-review other people's work
Each assignment will have a portion devoted to critique. I'll suggest some prompts that you can use to help you give good feedback to other people. To give feedback, comment on other people's pull requests.