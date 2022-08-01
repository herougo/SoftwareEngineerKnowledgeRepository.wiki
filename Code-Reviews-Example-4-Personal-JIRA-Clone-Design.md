This is code and design specs for a clone of the JIRA task management system. This is meant for utilizing the clean architecture design and gaining experience with it. The first draft is written in python for learning purposes.

[Design Doc](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Reviews-Example-4-Personal-JIRA-Clone-Design-Design-Doc)

### Create Issue Code

For simplicity, the following code focusses on one table called Issues (another name for tasks).

File Structure

- domain
  - entities: issues.py, users.py, ...
  - enums: feature_logic_names.py, ...
- application
  - features
    - issues: command_create_issue.py
  - feature_mediator.py
- infrastructure
  - persistence
    - sqlite: issues.py, users.py, registry.py
    - in_memory: issues.py, users.py, registry.py
    - utils.py
- external_apis
- web
  - client_app
  - utils.py
  - ...
- main: backend_config.py, app.py, env_variables.py
- tests
  - unit: domain, application, infrastructure
  - integration: application, main

Note:

- for listing contents of a folder, can use a colon or bullets with longer indentation. For example, infrastructure/persistence/sqlite/issue.py is a file path.
- we have the following layers: main > external_apis/web/infrastructure > application > domain

```python
# domain/enums/feature_logic_names.py

from enum import Enum

class Commands(Enum):
  CREATE_ISSUE = 'create_issue'
  ...

# values must not overlap with command values (have unit tests which check this)
class Queries(Enum):
  GET_ALL_ISSUES = 'get_all_issues'
  ...
```

application/features/issues/command_create_issue.py

```python
from dataclasses import dataclass

@dataclass
class CreateIssueCommandInput:
  ...

classCreateIssueCommandValidator:
  ...

class CreateIssueCommandHandler:
  def __init__(self, repository_collection):
    self._issues_repository = repository_collection.issues

  def handle(self, command_input: CreateIssueCommandInput):
    ...
```

application/feature_mediator.py

```python
?????????

class FeatureMediator:
  def __init__(self, repository_collection):
    self._repository_collection = repository_collection
    self._handlers = {name: self._build_handler(name) for name in _COMMAND_HANDLERS}

  def _build_handler(self, handler_name):
    kwargs = {
      arg_name: ...
      for arg_name in _HANDLER_ARGS[handler_name]
    }
    return _HANDLERS[handler_name](**kwargs)

  def send(self, feature_logic_name, payload):
    validator = _VALIDATORS.get(feature_logic_name, None)
    if validator:
      validator.validate(payload)
    handler = self._handlers[feature_logic_name]
    return handler.handle(payload)
```

infrastructure/persistence/sqlite/registry.py

```python
SQLITE_PERSISTENCE_DICT = {
  Entity.ISSUE.value: PersistenceConfig(SqliteIssueFactory, SqliteIssueGateway, SqliteIssueRepository, 
                                       [field.name for field in fields(Issue)])
}
```

infrastructure/persistence/registry.py

```python
from infrastructure.enums import Database
from infrastructure.persistence.sqlite.registry import SQLITE_PERSISTENCE_DICT

PERSISTENCE_DICT = {
  Database.SQLITE.value: SQLITE_PERSISTENCE_DICT 
}
```

web/utils.py

```python
def build_payload(request, data_class):
  ...

class WebFeatureMediator(FeatureMediator):
  def __init__(self, repository_collection):
    super(WebFeatureMediator, self).__init__(repository_collection)

  def send(self, feature_logic_name, request):
    try:
      feature_logic_input_dataclass = self._get_feature_logic_config(feature_logic_name).input_dataclass
      payload = build_payload(request, feature_logic_input_dataclass)
      result = super(WebFeatureMediator, self).send(feature_logic_name, payload)
      if result:
        json_result = result.to_json()
      else:
        json_result = None
      return Response(200, json_result)
    except Exception as ex:
      return Response(..., str(ex))
```

main/env_variables.py

```python
import os

_ENV_VARIABLE_NAMES = {'CONFIG_FILE_PATH'}

class _EnvironmentVariables:
  def __init__(self):
    for env_var_name in _ENV_VARIABLE_NAMES:
      assert not hasattr(self, env_var_name)
      setattr(self, env_var_name.lower(), os.environ.get(env_var_name, None))

env = _EnvironmentVariables()
```

main/app.py

```python
from domain.enums.feature_logic_names import Commands
from main.backend_config import BackendConfig
from main.env_variables import env
from infrastructure.repository_collection import RepositoryCollection
from web.web_feature_mediator import WebFeatureMediator
from flask import Flask, request

config = BackendConfig(env.config_file_path)
repository_collection = RepositoryCollection(config.db_type)
mediator = WebFeatureMediator(repository_collection)

app = Flask(__name__)

@app.route('/create_issue', methods=['POST'])
def hello():
   return mediator.send(Commands.CREATE_ISSUE.value, request)




```