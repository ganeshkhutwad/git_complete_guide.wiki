### Why Command Line
* **History:** It was originally designed as a command line tool and graphical clients came later.
* **New Features:** New features make it onto the command line well before they are integrated into a graphical client.
* **Online Help:** Online websites, blog and all resources uses command line tool.
* **Power:** The command line has more power.
* **Consistent** Commands work on all platforms.

### Why Source Control
* Source control is a type of backup. It's not just a normal backup that's difficult to access or restore.
* It's an ongoing backup of every version of your source you have made, creating a history, or a tail of changes.
* This allows you to undo changes that you have made or restore from previous known state.
* You could compare various revisions of your code.
* In the process of moving your exclusive residence of your source from your local system to a shared server.
* You source can allow collaboration and teamwork on a project. And, while working on a team, sometimes you need to know who to blame for breaking the latest build, or other opportunities for learning.
* Source control supports the concept of branching off to make changes in isolation.
* Context Switching
* Code Review

##### Source Control Options
1. Centralized
2. Decentralized / Distributed

**Centralized:**
* Free: Subversion, CVS
* Commercial: ClearCase, Perforce, Team Foundation Server (TFS)
* Requires connection to central server for most operations

**Distributed:**
* Mecurial (Hg).
* Git.
* Most operations are local.
* Central server not required.

### Why Git
* Distributed source control system.
* Massively Scales
* Open Source
* Developed for Linux project requirements
* Most operations are local
* Very fast
* Active Community

### Key Git Terminology
* First, in Git, collections of version controlled files are kept together in a repository.
* The repository also contains the history of changes and any special configuration.
* Generally, a repository would contain all the files related to a specific project or application.

##### Three states of Git
1. Working Directory
2. Staging Area (Pre-commit holding area)
3. Git Repository or Commit History

1. Working Directory:
* The working directory is the directory or folder on your computer that holds all the project or application files.
* Files within the working directory, may or may not be managed by Git.
* However, Git is aware of them. Normally, within the working directory is a hidden folder called the ".git" folder that contains the actual git repository.

2. Staging Area (Pre-commit holding area)
* In-between is the Git staging area, often referred to as the Git index, that is holding area for queuing up changes for the next commit.
* Since files in the staging area haven't been committed yet, you can move the files in and out of the staging area without impacting the Git repository, and its history of changes.
3. Git Repository or Commit History
* The Git repository manages the Git commit history, that is all the changes that are finalized and permanently part of the Git repository.

Note: The three states of Git are specific to the local Git repository.

##### Remote Repository (Github)
* Remote repository is just another repository with its own three states internally.
* Conceptually, I think of the remote repository as a fourth state.
* Since it is the last step in the basic Git workflow, and since few people use Git without a corresponding remote repository.

##### Master Branch
* Conceptually, branches work like they do in other source control systems;
* They are timelines that contain your changes.
* In Git, branches contain commits; when we start off, Git provides us with a default branch named master.
