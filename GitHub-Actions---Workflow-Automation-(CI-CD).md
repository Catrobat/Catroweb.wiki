# GitHub Actions FAQ

### What are GitHub Actions, and why should you use it?
[GitHub Actions](https://github.com/features/actions) are a service provided by [GitHub](https://github.com/), available for every repository on GitHub, to **automate any workflow during the software development life cycle**. GitHub Actions are optimized to work with GitHub repositories and GitHub events. Besides, the feedback is directly integrated into the GitHub web-interface.

By automating your workflows, you highly **reduce developers' manual workload**, and your work is **less prone to human errors**. Hence, GitHub Actions can significantly **reduce development costs**. The **reduced complexity** allows even non-developers to handle tasks with ease. Furthermore, the code to automate a workflow provides **implicit documentation** for future developers, preventing valuable information from being lost. 

### But what do GitHub Actions cost?
For open-source projects hosted in **public repositories** on GitHub, the service is entirely **free**. No monthly payments are necessary. Besides, there are **zero acquisition costs for the infrastructure** and **low maintainance costs** to run your workflows, since the GitHub team maintains all the infrastructure, no valuable resources must be invested in maintaining your automation services.

### Sounds too good to be true - What are the drawbacks?
There are certain limitations. For example, with free services, **only 20 machines** can run in parallel. Besides, a workflow can not run longer than 72 hours. However, usually, that is more than enough.
Moreover, projects using the **forking workflow only have limited writing permission** and access to credentials hidden in GitHub Secrets.
Fortunately, it is possible to create workarounds by using different events.

### So, how can I create GitHub Actions?
GitHub Actions are written in a data-serialization language commonly used for configuration files, called "YAML Ain't Markup Language" (YAML).
Every workflow is located directly in a project's repository in the `.github/workflows` directory. GitHub Actions run either on Linux, Windows, macOS, or even in a Docker container. Hence, you can set up the environment as you wish and create a script to run your workflow in any language you'd like. However, there are two different possibilities to create a workflow: reusing an existing action or building one from scratch. 

There already exists detailed [documentation on how to create workflows](https://docs.github.com/en/actions/configuring-and-managing-workflows/configuring-a-workflow). Hence, the basics of creating a workflow are not discussed in too much detail. This tutorial focuses on aspects, such as design desicions, that are not explicitly stated in the documentation. 

### Should I write every action from scratch?
Hell **no**. Why re-invent the wheel all over again. **Reusing actions** saves valuable time. For example, there are actions to [cache runs](https://github.com/marketplace/actions/cache), [upload](https://github.com/marketplace/actions/upload-a-build-artifact)/[download](https://github.com/actions/download-artifact) files(artifacts), [synchronize (Crowdin) translations](https://github.com/marketplace/actions/crowdin-action), or even work with the GitHub API to [create a pull request or post a comment](https://github.com/marketplace/actions/create-or-update-comment). Check out the [GitHub marketplace](https://github.com/marketplace) or their [Hackathons](https://githubhackathon.com/) to utilize the power of existing actions or just get inspired.

### But there exist no actions I could use?
Make sure to **check out also GitHub apps** in the marketplace. Most of them are free to use for open-source projects, and similar to GitHub Actions, they provide various bots to automate your workflows with a few configurations lines. For example, [Dependabot](https://dependabot.com/) manages and automatically updates all your third party code, while [Codecov](https://codecov.io/) can manage your code coverage reports. Once again, check out the [GitHub marketplace](https://github.com/marketplace).

### Do I need to write an action for every step?
**No**. Outsourcing the work in an independent action allows your code to be easily reused even by other projects. However, most actions in a workflow are so simple there is no need to use an action for them. Directly implement the logic in your workflows. GitHub Action composites allow you to reuse steps between a workflow without creating an action.

### What should I do if GitHub Actions have no support for a required feature?
Try it out yourself. GitHub Actions are still very new and under constant development. There is a high chance features that were not working or missing in the past are already working/integrated. That said, do not blindly trust any forums on the internet. Yes, that also counts for StackOverflow.

Most of the time, everything will be possible, it may just require a complicated workaround by manually implementing every step with certain scripts. However, before investing to much time, look at the [GitHub Actions roadmap](https://github.com/github/roadmap/projects/1) to see what is already planned. Besides, feel free to browse the [GitHub Actions community forum](https://github.community/c/github-actions/41) and start a new question. 

### What should I do if my GitHub Actions are failing randomly?
First, make sure it is not your fault. (E.g. Flaky tests) 
By looking at the GitHub Actions feedback, it should be immediately apparent who is responsible for the error.

In case of errors with third-party dependencies like a package manager, do not hesitate to create issue reports at their repositories. Typically you are not the only one with the problems, and they will be quickly resolved.

In case of network problems during the run of the workflows, head over to GitHub status to see if there are any known issues. Even if the status provides no information, **wait** a few hours. Typically the problems will be resolved. Else, feel free to contact the GitHub support.

### How can I access secrets at a pull request from a forked repository?
You can't. At least at the moment. However, you can use the on schedule event to run a script on the official repository that reacts to every pull request. This can come in handy for various actions requiring writing access to the repository, for example, to automatically label a pull request. As a sidenote, scheduled jobs only work once they are merged into the repository. Hence, to test out your implementation, it can be useful to create a second GitHub account. Then fork your forked repository. Merge the (scheduled) action in your forked repository and create a PR from your second forked repository to test its functionality. However, do not forget to reset your Git environment before creating a pull request to the official branch.

### What workflow trigger event should I use?

For further triggers, like on release, on issue, etc. check out the documentation.

#### The `on pull request` trigger/event.
Every CI job, such as automated builds or tests that must run on every contribution, can be initiated with the on `pull request` event as a trigger. Hence, actions will be executed at the creation of a pull request, but also every time a pull request is updated. Side note: Using a forking workflow, write permissions are missing - possible workaround: the `on schedule` event.

#### The `on push` (to master) trigger/event.
The `on push` event initiates actions that must be executed after a merge. Besides, events can be configured to only react to specific branches. This allows us to combine the `on push` event with the `master` branch. Hence, for example, we can start the release process on the merge of a pull request into the `master` branch.

#### The `on schedule` trigger/event.
However, various workflows can be independent of contributions to the project, such as automated daily synchronizations or weekly meeting note generations. The `on schedule` event allows Actions to workflows on schedule. 

#### The `on dispatch` trigger/event.
A dispatch trigger provides developers with maximum control on when a workflow should run. You have a workflow you need to run once a month, but have no idea when exactly? Workflows triggered by the manual dispatch event can be started directly with a simple click in the GitHub Actions interface at any time.

### I just want to see some real-world examples!

At **Catroweb** we are responsible for **[Catrobat's Share community platform](https://share.catrob.at/)**. To easy the development we extensively make use of GitHub Actions to implement our continuous integration (CI) and continuous delivery (CD) system. Besides, various additional workflows have been automated, such as the Crowdin translation synchronization process, our API code generation process, or a check to compare our supported bricks with all existing bricks in the Catroid project. 

So, what are you waiting for, head over to the **[Catroweb](https://github.com/Catrobat/Catroweb)** or [Catroweb-API](https://github.com/Catrobat/Catroweb-API)) **repositories **on GitHub. You find the exact implementations, in the [workflow directory at Catroweb](https://github.com/Catrobat/Catroweb/tree/develop/.github/workflows) or at the [API repository]((https://github.com/Catrobat/Catroweb/tree/develop/.github/workflows)). You might also want to check out the integrated [GitHub Actions feedback](https://github.com/Catrobat/Catroweb/actions) or the [pull request feedback](https://github.com/Catrobat/Catroweb/pull/913). 
A detailed description of each workflow and the challenges of their automation is provided by the following work: (ToDo: add link to confluence once published) In case you need more details about specific implementations or design decisions feel free to contact [the author](mailto:daniiel.metzner@gmail.com).

### Still need more information?
* search the web and especially the official documentation
* ask your team colleagues (especially seniors)
* try things out - have fun to experiment

Add your knowledge to this FAQ to help future developers!




