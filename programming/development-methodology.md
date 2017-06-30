# Development methodology

Early on, we realized that, to seize digital business opportunities, our development teams needed to modernize architecture and infrastructure processes to deliver high-quality, fault-tolerant, distributed applications. The challenge, however, lied on the ability to deliver that in a timely manner.

The software development life cycle at Linio has a clear strategic direction which allows us to frequently roll out additional and enhanced functionality in an agile fashion across all our environments. Our product management team takes concept-to-launch ownership, with a high degree of focus on collaboration support, and ties everything back to the fundamental focus around user stories.

We use Scrum to manage the development of our applications, from mobile to backend. We follow the process closely, describing our features in user stories, estimating and planning development sprints, each lasting for 2 weeks, and aiming to have incremental releasable software at the end of each sprint. Our story mapping process allows our project managers to construct a holistic view of what to expect from a project, and gives us clues as to what to monitor more closely and which challenges to address first. It is especially important at Linio due to the quick, iterative nature of our company.

In this setup, Product Managers often take both roles, as product owners and scrum masters, allowing a very close cooperation with developers and customers, and identifying potential issues early. Each product manager owns a single system or large feature, having the responsibility to plan roadmaps, write user stories, acquire accessory assets (such as design mockups), assign user stories to developers, and manage each story’s lifecycle to completion.

## Workflow

Our branch-based software development workflow supports our strategic direction of agility and quality. It was designed to integrate properly with our continuous integration and continuous delivery practices, without obstructing our delivery cadence. It also was designed to fit our automated functional and unit testing, static source code analysis and peer-based code-review processes that bring data-driven decision making to the table and drive quality improvement and risk reduction.

We have a single branch, called master, that contains all code we consider stable. That is the code being executed in live. We have two environments available: live and staging. Both contains code from the master branch. Deploys to live are "manual": they are not continuous and depend on a human "OK". This "OK" is given by the Product Owner once we've decided that the staging environment is ready to be presented to our customers.

Within our workflow, developers create a new branch from the stable branch and commit any changes required by the story they are working on. Once finished, they create a pull request, which is basically the request for the permission of merging those commits into the stable branch. The creation of a pull requests triggers the beginning of a discussion and analysis process: our Jenkins open-source automation server is responsible for executing all our automated test suites and our static source code analysis. The results from Jenkins are displayed in the pull request and they dictate if the pull request is eligible to be merged or not.

But that's only the first step: Other members of the team will discuss every change made by the developer and suggest improvements. The technical leader or architect of the project is responsible for the final review and approval of the pull request, which results in the merge of those commits in the stable branch. Once anything is merged to the stable branch, our Jenkins server will automatically deploy to our staging environment.

## Tools of the Trade

We also rely on a collection of tools and services that support the software development processes of architecture, design, and programming:

* Jira, for our issue management and project tracking, is essential for our agile planning and allowing us to deliver higher-quality applications with greater agility.
* Git, for our distributed version control system.
* GitHub, for our SaaS repository hosting, which also provides core functions for traceability, change management and quality management across all our codebases. This tool also gives us many development metrics, such as numbers of contributors and commits, amount, size, date and time of contributions, frequency, dependency analysis and more.
* Slack, for our team collaboration and enterprise productivity suite, providing essential tools such as dynamic multi-channel activity streams, social tagging and bookmarking and group formation.
* Jenkins, for our automated testing and source code analysis.
