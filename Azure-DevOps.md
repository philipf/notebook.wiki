# Faster workflow

## Installation
- Powershell Core 7.x or later
- Install Az Powershell Module: `Install-Module -Name Az -Scope CurrentUser -Repository PSGallery -Force`
- Install VS Team Powershell Module `Install-Module -Name VSTeam`

## VS Code extensions:
- Azure Pipelines - https://marketplace.visualstudio.com/items?itemName=ms-azure-devops.azure-pipelines
- Azure DevOps Snippets

## Run
Find <account> in `https://dev.azure.com/<account/`

Personal Access Token generated from:

ADO → User Setting → Personal Access Tokens

`Set-VSTeamAccount -Account <account> -PersonalAccessToken <personalAccessToken>`

`Test-VSTeamYamlPipeline -PipelineId 1 -FilePath .\azure-pipelines.yml -ProjectName PepDeploy`


## Reference:
- https://github.com/microsoft/azure-pipelines-tasks
- https://prcode.co.uk/2021/02/17/testing-azure-devops-pipelines-locally/
- https://methodsandpractices.github.io/vsteam-docs/docs/modules/vsteam/commands/Test-VSTeamYamlPipeline/