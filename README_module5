# Introduction to R and RStudio

## Learning Objectives

- Explain what R is.
- List the capabilities of R.
- Describe the RStudio environment.
- List the R libraries for Data Science.

## What is R?

R is a statistical programming language. It is a powerful tool for:
- Data processing and manipulation
- Statistical inference
- Data analysis
- Machine learning algorithms

## Capabilities and Uses of R

- Based on 2017 analysis, R was found to be mostly used by academics, healthcare, and government.
- R supports importing data from different sources, such as:
  - Flat files
  - Databases
  - Web
  - Statistical software such as SPSS and STATA
- R is preferred by some data scientists because its functions are easy to use.
- It is known for producing great visualizations.
- It contains packages to handle data analysis without the need to install additional libraries.

## What is RStudio?

RStudio is a popular Integrated Development Environment (IDE) for developing and running R language source code and programs. It improves and increases productivity with the R language.

## RStudio Environment

RStudio includes the following sections:

### 1. Syntax-Highlighting Editor
- Supports direct code execution.
- Provides a place to keep a record of your work.

### 2. Console
- Used for typing R commands.

### 3. Workspace and History Tab
- Workspace shows the list of R objects created during an R session.
- History shows the history of all previous commands.

### 4. Files Tab
- Shows files in the working directory.

### 5. Plots Tab
- Displays the history of plots created.
- Allows exporting plots to PDF or image files.

### 6. Packages Tab
- Displays external R packages available on the local computer.

### 7. Help Tab
- Provides help on R resources, RStudio support, packages, and more.

## Popular R Libraries for Data Science

| Library | Purpose |
|---|---|
| `dplyr` | Manipulating data |
| `stringr` | Manipulating strings |
| `ggplot` | Visualizing data |
| `caret` | Machine learning |

## RStudio Virtual Environment

Skills Network Labs provides an RStudio virtual environment to help learners practice what they learn in the course without needing to create an account, download, or install anything.

## Summary

In this video, you learned:
- The capabilities of R and its uses in Data Science.
- The RStudio interface for running R codes.
- Popular R packages for Data Science.

# Plotting in RStudio

## Learning Objectives

- List the R data visualization packages.
- Use the inbuilt R plot function.
- Use the R ggplot library to add functions and arguments to the plot.
- Add titles and names to the plot.

## Data Visualization in R

As data scientists, one of our many jobs is to produce insights using visualizations.

R has different packages for data visualization that can be used based on requirements.

To install these packages in an R environment, use the `install.packages()` command with the package name.

## Popular R Data Visualization Packages

### 1. ggplot
- Used for data visualizations such as histograms, bar charts, and scatterplots.
- Allows adding layers and components to a single visualization.

### 2. Plotly
- Used for web-based data visualizations.
- Visualizations can be displayed or saved as individual HTML files.

### 3. Lattice
- Used to implement complex, multi-variable data sets.
- It is a high-level data visualization library that can handle graphics without customizations.

### 4. Leaflet
- Used for creating interactive plots.

## Inbuilt R Plot Function

R has inbuilt functions to create plots and visualizations.

- The `plot()` function returns a scatterplot of the values versus the index.
- You can add lines and a title to make the visualization easier to read and understand.
- To add a line, specify the `type` argument.
- To add a title, use the `title()` function.

## Plotting with ggplot

The `ggplot` library of R can create informative visualizations.

- It can handle complex requests by adding layers to plots using different functions and arguments.
- The inbuilt dataset `mtcars` can be used to create a scatter plot.

### Steps to Create a Scatter Plot

1. Read the ggplot library into memory using the `library()` function.
2. Use the `ggplot()` function on the data frame `mtcars`.
3. Specify the X-axis as miles per gallon.
4. Specify the Y-axis as weight.
5. Add the `geom_point()` function to specify a scatter plot. Otherwise, it will return an empty plot.

## Adding Titles and Axis Names

- Use the `ggtitle()` argument to add a title.
- Use the `labs()` argument to specify appropriate names for both axes.
- This creates a graph with meaningful titles and axis names.

## GGally Library

- In the lab, you will recreate graphics with ggplot and the extension library called GGally.
- GGally extends ggplot by adding several functions.
- It reduces the complexity of combining geometric objects with transformed data.

## Summary

In this video, you learned about:
- Popular data visualization packages in R.
- Plotting with the inbuilt R `plot()` function.
- Plotting with `ggplot`.
- Adding titles and changing axis names using the `ggtitle()` and `labs()` functions.

# Overview of Git and GitHub

## 1. Introduction

Git and GitHub are popular environments among developers and data scientists for performing **version control** of source code files and projects and collaborating with others.

## 2. What is Version Control?

A version control system allows you to keep track of changes to your documents.

**Benefits of Version Control:**
- Easy to recover older versions of a document if you make a mistake.
- Makes collaboration with others easier.
- Keeps track of changes made by different contributors.

**Example:**

Let's say you've got a shopping list, and you want your roommates to confirm the things you need and add additional items.

- Without version control, you've got a big mess to clean up before you can go shopping.
- With version control, you know exactly what you need after everyone has contributed their ideas.

## 3. What is Git?

- Git is free and open-source software distributed under the GNU General Public License.
- Git is a distributed version control system.
- Users anywhere in the world can have a copy of your project on their own computer.
- When users make changes, they can sync their version to a remote server to share it with others.
- Git is one of the most common version control systems available.

**Git can be used to version control:**
- Source code
- Images
- Documents
- Any number of file types

## 4. What is GitHub?

GitHub is one of the most popular web-hosted services for Git repositories.

You can use Git without a web interface through a command-line interface.

**Other Git hosting services include:**
- GitLab
- Bitbucket
- Beanstalk

## 5. Basic Git and GitHub Terminologies

| Term | Description |
|---|---|
| SSH Protocol | A method for secure remote login from one computer to another. |
| Repository | Contains your project folders that are set up for version control. |
| Fork | A copy of a repository. |
| Pull Request | The way you request that someone reviews and approves your changes before they become final. |
| Working Directory | Contains the files and subdirectories on your computer that are associated with a Git repository. |

## 6. Basic Git Commands

| Git Command | Description |
|---|---|
| `git clone` | Clones an existing repository. |
| `git add` | Moves changes from the working directory to the staging area. |
| `git status` | Shows the state of your working directory and the staged snapshot of your changes. |
| `git commit` | Takes your staged snapshot of changes and commits them to the project. |
| `git reset` | Undoes changes that you've made to the files in your working directory. |
| `git log` | Allows you to browse previous changes to a project. |
| `git branch` | Lets you create an isolated environment within your repository to make changes. |
| `git checkout` | Lets you see and change existing branches. |
| `git merge` | Lets you put everything back together again. |

## 7. Creating a New Repository

When starting out with a new repository, you only need to create it once.

There are two ways to get started:

1. Create a repository locally and then push it to GitHub.
2. Clone an existing repository using the `git clone` command.

## 8. Learning Resources

GitHub provides resources to help beginners learn Git effectively and collaborate with data scientists around the world.

- Website: https://try.github.io
- Download Git cheat sheets.
- Practice Git tutorials.

## 9. Summary

Git is a distributed version control system that helps track changes in projects, while GitHub is a web-hosted platform for managing Git repositories and collaborating with others.

Learning essential Git commands helps developers and data scientists manage projects and collaborate effectively.

# Introduction to GitHub

## 1. Learning Objectives

After watching this video, you will be able to:

- Describe the purpose of source repositories.
- Explain how GitHub satisfies the needs of a source repository.

## 2. History of Git

- In the early 2000s, Linux development was managed under a free-to-use system known as **BitKeeper**.
- In 2005, BitKeeper changed to a for-fee system, which created problems for Linux developers.
- Linus Torvalds led a team to develop a replacement source-version control system called **Git**.

## 3. Key Characteristics of Git

The key characteristics of Git include:

1. **Strong Support for Non-linear Development**
   - Supports multiple development pathways and branches.

2. **Distributed Development**
   - Each developer can have a local copy of the full development history.

3. **Compatibility with Existing Systems and Protocols**
   - Supports the diversity of the Linux community.

4. **Efficient Handling of Large Projects**
   - Handles large development projects efficiently.

5. **Cryptographic Authentication of History**
   - Helps ensure that distributed systems have identical code updates.

6. **Pluggable Merge Strategies**
   - Supports different integration strategies for complex development pathways.

## 4. What is Special About the Git Repository Model?

- Git is designed as a distributed version-control system.
- It primarily focuses on tracking source code during development.
- Contains elements to:
  - Coordinate among programmers.
  - Track changes.
  - Support non-linear workflows.
- Created in 2005 by Linus Torvalds for the distribution of Linux kernels.

## 5. Git as a Distributed Version Control System

Git is a distributed version-control system used to track changes to content.

It serves as a central point for collaboration with a particular focus on agile development methodologies.

### Centralized vs Distributed Version Control

**Central Version Control System:**
- Every developer needs to check out code from the central system.
- Developers commit their changes back into the central system.

**Distributed Version Control System (Git):**
- Each developer has a local copy of the full development history.
- Changes are copied from one repository to another.
- Each developer can act as a hub.

## 6. Git Branching and Collaboration

- When Git is used correctly, there is a main branch that corresponds to the deployable code.
- Teams can continuously integrate changes that are ready to be released.
- Developers can simultaneously work on separate branches between releases.
- Git also allows centralized administration of tasks with access-level controls for each team.

## 7. Using Git and GitHub

Git can be used in different ways:

- Locally through the GitHub Desktop client.
- Directly through a browser connected to the GitHub web interface.

## 8. What is GitHub?

- GitHub is an online hosting service for Git repositories.
- GitHub is hosted by a subsidiary of Microsoft.
- GitHub offers:
  - Free accounts.
  - Professional accounts.
  - Enterprise accounts.
- As of August 2019, GitHub had over 100 million repositories.

## 9. What is a Repository?

A repository is:

- A data structure for storing documents, including application source code.
- A place that can track and maintain version control.

## 10. What is GitLab?

GitLab is a complete DevOps platform delivered as a single application.

GitLab provides access to Git repositories controlled by source code management.

### Features of GitLab

Developers can:

1. **Collaborate:** Review code, make comments, and help improve each other's code.
2. **Work Locally:** Work from their own local copy of the code.
3. **Branch and Merge:** Branch and merge code when required.
4. **Streamline Testing and Delivery:** Use built-in Continuous Integration (CI) and Continuous Delivery (CD).

## 11. Summary

- GitHub is the online hosting service for Git repositories.
- Repositories store documents, including application source code.
- Repositories enable contributors to track and maintain version control.
- Git is designed as a distributed version-control system.
- Git primarily focuses on tracking source code during development.
- Git contains elements to coordinate among programmers, track changes, and support non-linear workflows.

# GitHub Repositories

## 1. Learning Objectives

After watching this video, you will be able to:

- Explain how to sign up for a GitHub account.
- Describe how to create a repository.

## 2. How to Create a GitHub Account

Signing up for a free personal account on GitHub is quick and easy.

**Steps to create an account:**

1. Visit the GitHub website: https://github.com
2. Choose a username.
3. Enter your email address.
4. Select a password.
5. Click **Sign up for GitHub**.
6. Complete the verification test to prove that you are a person.
7. Click **Join a free plan**.
8. Select a personal, free account (the default option).
9. Answer questions about your work, programming experience, and interests. You can skip these questions if you want.
10. Verify your email address by responding to the verification email sent by GitHub.

## 3. GitHub Starting Points

After creating an account, GitHub provides some starting points.

You can choose to:

- Create a repository.
- Create an organization.
- Take the Introduction to GitHub course.
- Skip these options and get straight to work.

## 4. What is an Organization?

An organization is a collection of user accounts that owns repositories.

- Organizations have one or more owners.
- Owners have administrative privileges for the organization.

## 5. GitHub Learning Resources

GitHub provides many resources to help users work effectively.

- GitHub Guide
- Introduction to GitHub Course
- GitHub Documentation

## 6. What is a GitHub Repository?

The heart of a Git-based project is the repository.

A repository is a data structure for storing documents, including application source code, which tracks and maintains version control.

A repository contains all your code and related project artifacts.

**Examples of repository contents:**

- **README file:** Describes the purpose of the project.
- **License:** Expresses the ways in which people can use your code.
- Source code and other project files.

## 7. Types of GitHub Repositories

You can create two types of repositories:

### Public Repository
- Searchable by everyone.
- Can be seen by everyone.

### Private Repository
- Only available to people with accounts that have permission to see it.

## 8. GitHub Repository Tabs

When you create a repository, you will notice several tabs. The repository usually opens to the **Code** tab.

### 1. Code
- Contains all the source files.
- Initially, Git was created as a source code repository.
- Nowadays, different types of files can be stored here.
- If you create a README file and/or license, they will appear here.

### 2. Issues
- Used to track and plan project activities.
- Lists all open items against your project.

### 3. Pull Requests
- Part of the collaboration mechanism with other users.
- Defines changes that are committed and ready for review before being merged into the main branch.

### 4. Projects
- Provides tools for managing, sorting, and planning different projects.
- Supports project collaboration.

### 5. Wiki
- Provides a space for project-related documentation and communication.

### 6. Security
- Provides security-related tools and information.

### 7. Insights
- Provides information and insights about the project.

### 8. Settings
- Allows repository personalization.
- You can change the name of your repository.
- You can control repository access.

## 9. Summary

In this video, you learned:

- How to create and verify a GitHub account.
- Repositories are storage structures that can hold code.
- Repositories can track issues.
- Repositories enable collaboration with others.
- GitHub repositories can be public or private.
- Different repository tabs provide tools for code management, collaboration, planning, security, and settings.

# Creating a GitHub Repository and Managing Files

## 1. Introduction

In the previous video, you learned about Git and GitHub.

Before starting, register for a GitHub account and log in.

## 2. How to Create a New Repository

**Steps to create a repository:**

1. Click the **Plus (+)** icon.
2. Click **New Repository**.
3. Provide the following details:

   - **Repository Name:** Give your new repository a name.
   - **Description:** Optionally add a description of your repository.
   - **Visibility:** Choose whether the repository will be Public or Private.
   - **Initialize with README:** Select this option to initialize the repository with a README file.

4. Click **Create Repository**.

After creating the repository, you will be redirected to your newly created repository.

The root folder of the repository is listed by default, and it contains one file: `README.md`.

## 3. How to Edit a README File

You can edit the README file directly in your browser.

**Steps:**

1. Open the repository.
2. Click the pencil icon to open the online editor.
3. Change or update the README text.
4. Scroll down to the **Commit Changes** section.
5. Add a commit message.
6. Optionally add a description.
7. Click **Commit Changes**.

**Commit Changes:** It is used to save your changes to the repository.

To verify your changes, go back to the repository home screen by clicking the repository name link.

The updated README file will be displayed.

## 4. How to Create a New File Using GitHub Web Editor

GitHub provides a built-in web editor that runs directly in the browser.

**Steps:**

1. Click **Add File**.
2. Select **Create New File**.
3. Provide the file name.

   Example: `firstpython.py`

4. Add a comment describing your code.
5. Write the Python code.
6. Click **Commit Changes** to save the file.

After committing, the new file will be added to your repository.

The repository listing also shows when a file was added or changed.

## 5. How to Edit an Existing File

When you need to change an existing file:

1. Click the file name.
2. Click the pencil icon.
3. Make your required edits.
4. Click **Commit Changes** to save the changes.

## 6. How to Upload Files from Your Local System

You can also upload files from your computer directly into a GitHub repository.

**Steps:**

1. Open the repository home screen.
2. Click **Add File**.
3. Choose **Upload Files**.
4. Click **Choose Your Files**.
5. Select the files you want to upload from your local system.
6. Wait for the upload process to finish.
7. Click **Commit Changes**.

After committing, the repository will display the uploaded files.

## 7. Summary

In this video, you learned how to:

- Create a new GitHub repository.
- Edit a README file using the online editor.
- Save changes using Commit Changes.
- Create a new file using the GitHub web editor.
- Edit an existing file.
- Upload files from your local computer to a GitHub repository.

# GitHub: Working with Branches

## 1. Learning Objectives

After watching this video, you will be able to:

- Define a GitHub branch.
- Create master and child branches.
- Describe how to merge branches.
- Create a Pull Request (PR).

## 2. What is a Branch?

A branch is a snapshot of your repository to which you can make changes.

- It is a copy of the master branch.
- It can be used to develop and test workflow changes.
- After testing, changes can be merged into the master branch.

## 3. Master Branch

In Git and GitHub, there is a main branch traditionally called **master**.

- It contains the deployable code.
- It is the official working version of your project.
- It is meant to be stable.
- It is advisable not to push untested code into the master branch.

## 4. Child Branch

If you want to change the code or workflow in the master branch, you can create a copy of the master branch. This is called a child branch.

In the child branch, you can:

- Make changes and experiments.
- Build and edit code.
- Test the changes.
- Merge the changes back into the master branch after testing.

All changes are made outside the main branch. Until you merge them, the original workflow remains unchanged.

## 5. Why Do We Use Multiple Branches?

Multiple branches can be created to ensure that changes made by one team member do not affect or interrupt the workflow of other members.

Branches can be merged with the master branch after the workflow is properly tested and approved.

## 6. How to Create a New Branch in GitHub

**Steps:**

1. Open your GitHub repository.
2. Click the branch selector drop-down arrow.
3. Create a new branch.
4. Name the new branch `child-branch`.
5. Press Enter.

Now, the repository has two branches:

- Master branch
- Child branch

You can check the branches by selecting the child branch from the branch selector drop-down list.

**Important:** All the content in the master branch is copied to the newly created child branch.

## 7. How to Add a File to the Child Branch

You can add files to the child branch without adding them to the master branch.

**Steps:**

1. Select the child branch from the branch selector drop-down list.
2. Click **Create New File**.
3. Name the file `test_child.py`.
4. Add a few lines of Python code.

Example:

```python
print("Hello from child branch")
```

5. Scroll down to the **Commit new file** section.
6. Add a descriptive commit message.

Example:

`Create test_child.py`

7. Click **Commit new file**.

The file is now added to the child branch.

### Verify the Changes

- Go to the master branch using the branch selector.
- Check whether `test_child.py` exists.
- You will see that the new file is not added to the master branch.

## 8. What is a Pull Request (PR)?

A Pull Request is a way to propose changes from one branch to another branch.

Pull requests:

- Show the differences in content between two branches.
- Notify other team members about changes and edits.
- Allow team members to review and approve contributions.
- Help collaborate before merging changes into the main branch.

Ideally, another team member reviews the changes and approves them before they are merged into the master branch.

## 9. How to Create a Pull Request

After creating the new file and testing it, you can merge the changes from the child branch into the master branch using a Pull Request.

**Steps:**

1. Open the child branch.
2. Click **Compare and Pull Request**.
3. Scroll down to see the comparison between both branches.
4. Review the changes.

Example comparison:

- 1 file changed.
- 2 additions.
- 0 deletions.

5. Add a title for the Pull Request.
6. Optionally add a comment.
7. Click **Create Pull Request**.

The Pull Request will be created, and its details will be displayed.

## 10. How to Merge a Pull Request

After reviewing the changes:

1. Click **Merge Pull Request**.
2. Click **Confirm**.

You will receive confirmation that the Pull Request has been successfully merged.

Now, the changes from the child branch are added to the master branch.

## 11. How to Delete a Branch

After merging the child branch, you can delete it if you no longer need to edit or add new information.

The child branch has now been completely merged with the master branch.

### Verify the Final Changes

- Select the master branch.
- Check whether the `test_child.py` file exists.

You will find that the file is now available in the master branch.

## 12. Summary

In this video, you learned:

- A branch is a snapshot of your repository where you can make changes.
- The master branch contains the official working version of the project.
- In the child branch, you can build, edit, and test changes.
- After testing, changes can be merged into the master branch.
- Multiple branches allow team members to work independently without affecting each other's workflows.
- A Pull Request is a way to notify other team members about changes and edits to the main branch.
- Pull Requests support code review, approval, and collaboration before merging changes.
