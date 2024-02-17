# $${\color{#f51490}My \space Week\space4 \space Entry}$$

**Week 1:**    11 - 17 February

**Date:**      17 February

### Key Concepts Learned:
Focus for this week’s learning was on Configuration Management Systems. While the name can be misleading such that on would think its about managing systems configuration but really it is not that. This topic deals with the entire life cycle of Changes made to the application or product in its life cycle. It primarily deals with primary questions dealing with questions such as What changes were made, Who made them, Why where they made and When were they made. Also looked into the need of having a Configuration Management (CM) System such as characteristics of software that make the inclusion of CM system indispensable and what are primary best practices that any CM system should follow such as:
Centralized CM, Secured Access, Continuous Integration, Branching and Auditing.
Each of the attributes are must to have in any CM system to ensure that management of changes are moth and does not lead to any chaos.
Apart from that we also looked into 4 main pillars of configuration management, that are:
* Configuration Identification
* Configuration Control
* Configuration Status Accounting
* Configuration Audits

For each of these areas we looked in depth about the role and activities that are performed in these areas. For examples Baseline components are set in Configuration Identification, Configuration Control deals with making mechanisms available for evaluating and approving/disapproving change requests, Configuration status accounting provides traceability of changes to baseline and Configuration Audits are to help with compliance and other auditing needs.
In addition to these we also look at need of having smoke tests automatically included in any CM systems.

### Application in Real Projects:
There would be rare real projects that in current time would be not using any CM system. There are various CM systems available in both format personal project and organization projects. A few examples of these system are Git, Azure DevOps, AWS CodeCommit, Helix Core etc. In our private projects for example for our course, often students use GitHub as easily available CM system. Most of the Open Source Projects are hosted on Github. We can take example of Open Source Software(OSS) and learn from usage of github to get practical understanding of CM systems and their usefulness. For instance, A contemporary tech stack that includes React.js for the front end, Node.js for the back end, MongoDB for the database, and GitHub Actions for continuous integration and deployment (CI/CD) powers the OpenTasker project, a web application for task management. To guarantee efficient development and maintenance procedures, important Configuration Management (CM) techniques are implemented in project management.

The project divides its work into two primary branches—main for stable releases and develop for continuous development—using Git version management. When new features and bug fixes are created in distinct branches (feature/ or fix/) that branch off from develop, branching is used. This makes sure that the development process is structured and that only tested and reliable code is on the main branch.

GitHub Issues is used for issue tracking; it is the main hub for organizing feature requests, bug reports, and project-related conversations. Labels are used to classify issues, making it possible to organize and prioritize tasks effectively. Pull Requests (PRs), which are connected to the related issues, are the means by which contributions to the project are made. By linking them together, all contributions are guaranteed to be linked to a particular requirement or bug. To ensure code quality, PRs are subjected to a stringent code review procedure by the project maintainers. Because the main branch is protected, PRs can only be merged upon review and successful completion of all required CI checks.

The project's workflow depends heavily on continuous integration, and GitHub Actions is set up to execute automatically. testing and linting for all pull requests to the main and develop branches. Only high-quality code is integrated into the codebase thanks to this automation, which also aids in the early detection of problems.

The project's documentation is essential to its success; a comprehensive README and Wiki offer setup instructions, guidelines for contributions, and usage instructions. This thorough documentation makes sure that both users and contributors know exactly how to work with

### Peer Interactions:
I spoke and worked with my project team members multiple times this week to ensure that we had everything in place for the submission of first deliverable and we also brainstorm ideas for the project pitch and went through major points that we wanted to talk about. Apart from that we also discussed our queries specifically around Effort Estimation since we had quite a few questions around various Estimation techniques that were covered.

### Challenges Faced:
Although configuration management intuitively was easy to understand, the reason being I have been working with quite a few configuration management systems like github, Azure Devops and Jira Software. However, I have always found difficulty in understanding how to ensure that changes are properly integrated without causing disruptions basically how continuous integration can be effectively managed while large number of people are working on the project and probably on same files.
 
### Personal development activities:
Incidentally may be at the right time while I was studying about configuration management and how branching can effectively help in  maintaining integrity of the main or master branch, I faced a situation where I had to learn about a concept called rebasing branch and this video helped me understanding fundamentals: https://www.coursera.org/lecture/version-control-with-git/sourcetree-rebasing-Miziw 
I also read quite a few articles on Configuration Management to reinforce my understanding on the areas covered in CM systems. A couple of articles that I read are: https://www.linkedin.com/advice/3/how-does-configuration-management-help and https://www.linkedin.com/pulse/configuration-management-plan-overview-sunil-zarikar-0bozf/?trk=articles_directory 

### Goals for the Next Week:
This weekend and next week from learning perspective I would do readings on Project Planning and would start with revision for all the topics covered so far, in preparation for the upcoming mid-term exam. I also will be practicing some quiz questions once professor shares the question with us. Whole of next week would be devoted in preparation of the exam. 
