## Contributing to the .NET Micro Framework
While the .NET Micro Framework is sponsored by Microsoft Open Technologies it is an Open Source project and therefore we encourage and welcome contributions from the development community. As with any Open Source project - in order to avoid complete chaos and mass fragmentation, there are a few rules to follow.

### Pre-requisites for Contributing
1. Sign a [Contribution License Agreement (CLA)](Contribution License Agreement) (One time activity)
2. Fork the repository into your own GitHub account  
Forking the repository is a simple click on the "Fork" button on the repositories page in GitHub.
3. Clone your Forked GitHub repository to your local development machine

### Basic Workflow for Contributions  
1. Create a dedicated branch for your changes in your local repository
2. Make your changes and commit them to your local branch
3. Ensure that the your changes can be merged into "upstream" NETMF repository without any conflicts 
  1. In your local repository, configure a remote to "upstream" NETMF repository
  2. Fetch upstream changes done by other contributors   
  3. Rebase your local branch on top of the upstream changes
4. Push your local branch to your GitHub repository
5. Create a Pull Request from your GitHub repository to "upstream" NETMF repository
6. Respond to review comments on your changes  
This may entail additional changes to your code with an update to the Pull Request in order to fix issues, meet guidelines etc...
7. Core team member commits changes to origin repository
Once the Pull Request is approved a core member of the team will apply the changes to the NETMF repository so they are available for everyone to include. 
