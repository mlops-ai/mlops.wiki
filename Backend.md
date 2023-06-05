# MLOps - Backend

## Routers

### Project routers

<br>

#### GET /projects/

Get all projects

**Arguments:**

* **None**

**Returns:**

* **List[Project]**: List of all projects

<br>

#### POST /projects/

Add new project

**Arguments:**

* **project(Project)**: Project to add

**Returns:**

* **Project**: Added project

<br>

#### GET /projects/base

Get base information about all projects.

**Arguments:**

* **None**

**Returns:**

* **List[DisplayProject]**: List of base information about all projects

<br>

#### GET /projects/{id}/base

Get base information about project by id.

**Arguments:**

* **id (PydanticObjectId)**: Project id

**Returns:**

* **DisplayProject**: Base information about project.

<br>

#### GET /projects/archived

Get all archived projects.

**Arguments:**

* **None**

**Returns:**

* **List[Project]**: List of all archived projects

<br>

#### GET /projects/{id}

Get project by id.

**Arguments:**

* **id (PydanticObjectId)**: Project id

**Returns:**

* **Project**: Project with given id.

<br>

#### PUT /projects/{id}

Update project by id.

**Arguments:**

* **id (PydanticObjectId)**: Project id

**Returns:**

* **Project**: Updated project.

<br>

#### DELETE /projects/{id}

Delete project by id.

**Arguments:**

* **id (PydanticObjectId)**: Project id

**Returns:**

* **None**

<br>

#### GET /projects/title/{title}

Get project by title.

**Arguments:**

* **title (str)**: Project title

**Returns:**

* **Project**: Project with given title.

<br>

### Experiment routers
<br>
#### GET /projects/{project_id}/experiments/

Retrieve all experiments.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id

**Returns:**

* **List[Experiment]**: List of experiments for the project

<br>

#### POST /projects/{project_id}/experiments/

Add new experiment.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id
* **experiment (Experiment)**: Experiment

**Returns:**

* **Experiment**: Experiment

<br>

#### GET /projects/{project_id}/experiments/{id}

Retrieve experiment by id.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id
* **id (PydanticObjectId)**: Experiment id

**Returns:**

* **Experiment**: Experiment

<br>

#### PUT /projects/{project_id}/experiments/{id}

Update experiment by id.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id
* **id (PydanticObjectId)**: Experiment id
* **updated_experiment (UpdateExperiment)**: Updated experiment

**Returns:**

* **Experiment**: Experiment

<br>

#### DELETE /projects/{project_id}/experiments/{id}

Delete experiment by id.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id
* **id (PydanticObjectId)**: Experiment id

**Returns:**

* **None**

<br>

#### DELETE /projects/{project_id}/experiments/name/{name}

Retrieve experiment by name.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id
* **name (str)**: Experiment name

**Returns:**

* **Experiment**: Experiment

<br>

#### POST/projects/{project_id}/experiments/delete_iterations

Delete iterations by ids.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id
* **experiment_dict (Dict[PydanticObjectId, List[PydanticObjectId]])**: Dictionary with experiment id as key and list of iteration ids as value

**Returns:**

* **None**

### Iteration routers

<br>

#### GET /projects/{project_id}/experiments/{experiment_id}/iterations/

Retrieve all iteration for selected experiment.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id
* **experiment_id (PydanticObjectId)**: Experiment id

**Returns:**

* **List[Iteration]**: List of iterations

<br>

#### POST /projects/{project_id}/experiments/{experiment_id}/iterations/

Add new iteration to experiment.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id
* **experiment_id (PydanticObjectId)**: Experiment id
* **iteration (Iteration)**: Iteration

**Returns:**

* **Iteration**: Iteration added to experiment

<br>

#### GET /projects/{project_id}/experiments/{experiment_id}/iterations/{id}

Retrieve iteration by id.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id
* **experiment_id (PydanticObjectId)**: Experiment id
* **id (PydanticObjectId)**: Iteration id

**Returns:**

* **Iteration**: Iteration

<br>

#### PUT /projects/{project_id}/experiments/{experiment_id}/iterations/{id}

Update iteration by id.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id
* **experiment_id (PydanticObjectId)**: Experiment id
* **id (PydanticObjectId)**: Iteration id
* **updated_iteration (UpdateIteration)**: Updated iteration

**Returns:**

* **Iteration**: Updated iteration

<br>

#### DELETE /projects/{project_id}/experiments/{experiment_id}/iterations/{id}

Delete iteration by id.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id
* **experiment_id (PydanticObjectId)**: Experiment id
* **id (PydanticObjectId)**: Iteration id

**Returns:**

* **None**

<br>

#### GET /projects/{project_id}/experiments/{experiment_id}/iterations/name/{name}

Retrieve all iterations by name.

**Arguments:**

* **project_id (PydanticObjectId)**: Project id
* **experiment_id (PydanticObjectId)**: Experiment id
* **name (str)**: Iteration name

**Returns:**

* **List[Iteration]**: List of iterations with selected name

### Dataset routers

<br>

#### GET /datasets/

Retrieve all datasets.

**Arguments:**

* **None**

**Returns:**

* **List[Dataset]**: List of datasets

<br>

#### POST /datasets/

Create dataset.

**Arguments:**

* **dataset (Dataset)**: Dataset

**Returns:**

* **Dataset**: Dataset

<br>

#### GET /datasets/non-archived

Get all non-archived datasets.

**Arguments:**

* **None**

**Returns:**

* **List[Dataset]**: List of all non-archived datasets

<br>

#### GET /datasets/archived

Get all archived datasets.

**Arguments:**

* **None**

**Returns:**

* **List[Dataset]**: List of all archived datasets

<br>

#### GET /datasets/name/{name}

Retrieve dataset by name.

**Arguments:**

* **name (str)**: Dataset name

**Returns:**

* **Dataset**: Dataset

<br>

#### GET /datasets/{id}

Retrieve dataset by id.

**Arguments:**

* **id (PydanticObjectId)**: Dataset id

**Returns:**

* **Dataset**: Dataset

<br>

#### PUT /datasets/{id}

Update dataset by id

**Arguments:**

* **id (PydanticObjectId)**: Dataset id
* **dataset (UpdateDataset)**: Dataset

**Returns:**

* **Dataset**: Dataset

<br>

#### DELETE /datasets/{id}

Delete dataset by id

**Arguments:**

* **id (PydanticObjectId)**: Dataset id

**Returns:**

* **None**