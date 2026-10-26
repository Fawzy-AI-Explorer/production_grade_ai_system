# production_grade_ai_system


## Github Repo Setup

- create a new repository on GitHub
- get your personal access token
    GitHub >> your photo >> Settings : Developer settings >  Personal access tokens > Fine-grained tokens > generate new token >
assign a token name, owner, expiration period, access (public or all repos or specific repository)., Permissions (Meta data [Read-only] & Contents & Workflows & Actions [Read and write] ).
- Generate: copy token string securely, as it will not be displayed again
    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

- in terminal : git clone https://<RSONAL_ACCESS_TOKEN>@github.com/<USERNAME>/<REPO_NAME>.git

## Create and activate a Python virtual environment
```python
python --version
uv venv .venv --python 3.11   
source .venv/Scripts/activate   
```

## create branch
``` python
create a new branch and switch to it   
git checkout -b "branch_name"   
# or    
# create a new branch   
git branch "branch_name"   
# switch to the new branch     
git switch "branch_name"    
```


## Project Structure

- '.vscode' Folder: contains VS Code settings and configurations for the project. It may include settings for code formatting, linting, debugging, and other project-specific configurations.
    - 'settings.json': This file contains project-specific settings for VS Code, such as Python interpreter path, formatting options, and other preferences.

- 'pyproject.toml': project metadata, Python requirements, dependencies, and tool configuration.

- '.env': This file is used to define environment variables for the project. It can include sensitive information such as API keys, database credentials, and other configuration settings.

- '.env.example': This file serves as an example of the '.env' file. It provides a template for the required environment variables without exposing sensitive information.

- .env.production: This file contains environment variables specific to the production environment. It may include production database credentials, API keys, and other settings required for deployment.

- .env.development: This file contains environment variables specific to the development environment.

- how to install libraries in the virtual environment
    - make sure you have activated the virtual environment.
    - using `uv`
        - `uv add <library_name>`: This command adds a library to the `project.toml' file and installs it in the virtual environment. 



### How to load the env variables from the .env file

- using `pydantic-settings` library `uv add pydantic-settings`
- `src/config/setting.py` => Application configuration management file
```python

class Environment(StrEnum):
    pass
# defines the possible environments for the application, such as development, production, and testing.

def get_environment() -> Environment:
    pass
# function that retrieves the current environment setting from the environment variables. It returns an instance of the Environment enum based on the value of the APP_ENV variable in the `.env` file. If the variable is not set, it defaults to "development".
# get APP_ENV from `.env` file if it exists, otherwise default to "development"

def load_env_file() -> str | Path | None:
    pass
# load env file retrieved from `env = get_environment()`.
# check if the env_file retrieved from get_environment() exists load it if not then fallback to .env.

class Settings(BaseSettings):
    pass
# 


```
