The Github service allows you to connect your Github account to HarmonieWeb. It works with an OAuth2 authentication.

This service provides 2 triggers and 3 actions.

## Triggers

### New commit

This trigger is triggered when a new commit is pushed on a repository.

#### Fields

| Name | Type | Description |
| --- | --- | --- |
| Repository | Text | The repository to watch for new commits (format: `owner/repository`) |

### New branch

This trigger is triggered when a new branch is created on a repository.

#### Fields

| Name | Type | Description |
| --- | --- | --- |
| Repository | Text | The repository to watch for new branches (format: `owner/repository`) |

## Actions

### Create a repository

This action creates a new repository in your personal account.

#### Fields

| Name | Type | Description |
| --- | --- | --- |
| Repository name | Text | The name of the repository to create |

### Create an issue

This action creates a new issue in a repository.

#### Fields

| Name | Type | Description |
| --- | --- | --- |
| Repository | Text | The repository where to create the issue (format: `owner/repository`) |
| Title | Text | The title of the issue |

### Write file

This action writes a file in a repository. If the file already exists, it will be overwritte. Otherwise it will be created with the given content.

#### Fields

| Name | Type | Description |
| --- | --- | --- |
| Repository | Text | The repository where to write the file (format: `owner/repository`) |
| Commit message | Text | The message of the commit that will create or update the file |
| File path | Text | The name of the file |
| Content | Text | The content of the file |
