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

<br>
<br>

## Model

<br>

### Project model

**Attributes:**
* **id (str)**: Project ID.
* **title (str)**: Project title.
* **description (str)**: Project description.
* **status (str)**: Project status.
* **archived (bool)**: Project archived status.
* **created_at (datetime)**: Project creation date.
* **updated_at (datetime)**: Project last update date.
* **experiments (List[Experiment])**: List of experiments in the project.

<br>

### UpdateProject model

**Attributes:**
* **title (str)**: Project title.
* **description (str)**: Project description.
* **status (str)**: Project status.
* **archived (bool)**: Project archived status.
* **updated_at (datetime)**: Project last update date.

<br>

### DisplayProject model

**Attributes:**
* **id (str)**: Project ID.
* **title (str)**: Project title.
* **description (str)**: Project description.
* **status (str)**: Project status.
* **archived (bool)**: Project archived status.
* **created_at (datetime)**: Project creation date.
* **updated_at (datetime)**: Project last update date.
* **experiments (List[str])**: List of experiments in the project.

<br>

### Experiment model

**Attributes:**

* **id (PydanticObjectId)**: Experiment ID.
* **project_id (PydanticObjectId)**: Project ID.
* **name (str)**: Experiment title.
* **description (Optional[str])**: Experiment description.
* **created_at (datetime)**: Experiment creation date.
* **updated_at (Optional[datetime])**: Experiment last update date.
* **iterations (List[Iteration])**: Experiment iterations.

<br>

### UpdateExperiment model

**Attributes:**

* **name (Optional[str])**: Experiment title.
* **description (Optional[str])**: Experiment description.
* **updated_at (datetime)**: Experiment last update date.

<br>

### Iteration model

**Attributes:**
* **id (PydanticObjectId)**: Iteration id.
* **experiment_id (PydanticObjectId)**: Experiment id.
* **project_id (PydanticObjectId)**: Project id.
* **experiment_name (str)**: Experiment name.
* **project_title (str)**: Project title.
* **user_name (str)**: User name.
* **iteration_name (str)**: Iteration title.
* **created_at (datetime)**: Iteration creation date.
* **metrics (Optional[dict])**: Iteration metrics.
* **parameters (Optional[dict])**: Iteration parameters.
* **path_to_model (Optional[str])**: Path to model.
* **model_name (Optional[str])**: Model name.
* **dataset (Optional[DatasetInIteration])**: Dataset.
* **interactive_charts (Optional[List[InteractiveChart]])**: Interactive charts list.

<br>

### UpdateIteration model

**Attributes:**
* **iteration_name (str)**: Iteration title.

<br>

### ImageChart model

**Attributes:**
* **id (PydanticObjectId)**: Chart id.
* **name (str)**: Chart name.
* **image_path (str)**: Path to the dataset
* **encoded_image (str)**: base64 encoded chart image

<br>

### InteractiveChart model

**Attributes:**
* **id (PydanticObjectId)**: Chart id.
* **chart_type (str)**: Chart type.
* **name (str)**: Logical name of chart.
* **chart_title (str)**: Chart title.
* **chart_subtitle (Optional[str])**: Chart subtitle.
* **x_data(List[float])**: X data.
* **y_data (List[float])**: Y data.
* **y_data_names (Optional[List[str]])**: Y data names.
* **x_label (Optional[str])**: X label.
* **y_label (Optional[str])**: Y label.
* **x_min (Optional[float])**: X axis minimum value.
* **x_max (Optional[float])**: X axis maximum value.
* **y_min (Optional[float])**: Y axis minimum value.
* **y_max (Optional[float])**: Y axis maximum value.
* **comparable (Optional[bool])**: Is comparable.

<br>

### Dataset model

**Attributes:**
* **id dataset_name (str)**: Dataset name
* **path_to_dataset (str)**: Path to dataset
* **dataset_description (str)**: Dataset description
* **tags (str)**: Dataset tags
* **archived (bool)**: Dataset status
* **created_at (datetime)**: Date and time of dataset creation
* **updated_at (datetime)**: Date and time of dataset update
* **version (str)**: Dataset version
* **linked_iterations (Dict)**: Linked iterations (key - iteration id, value - (project_id, experiment_id)

<br>

### DatasetInIteration model

**Attributes:**
* **id (PydanticObjectId)**: Dataset id.
* **name (Optional[str])**: Dataset name.
* **version (Optional[str])**: Dataset version.

<br>

### UpdateDataset model

**Attributes:**
* **dataset_name (str)**: Dataset name
* **path_to_dataset (str)**: Path to dataset
* **dataset_description (str)**: Dataset description
* **tags (str)**: Dataset tags
* **archived (bool)**: Dataset status
* **version (str)**: Dataset version
* **updated_at (datetime)**: Date and time of dataset update