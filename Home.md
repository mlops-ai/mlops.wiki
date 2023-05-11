# MLOPS Tracking Module

Tracking module is used to track machine learning module during the process of their creation, training and evaluation. It allows users to store the most important information about the model (model name, dataset, parameters etc.) and later displays the information in MLOPS App to provide insight.

## Projects

An MLOPS Project is a single machine learning project that consists of multiple experiments and models run as iterations

### mlops.tracking.create_project (title, description = None, status = 'not_started', archived = False)

Function creates a project based on the unique title.

**Parameters:**

* **title:** string

  Title of the created project

* **description:** string, _optional_

  Description of the created project

* **status**: status string, _optional_

  Status of the created project

* **archived**: bool, _optional_
  
  Archived status of the created project

**Returns:**

* **project**:
  
  Dictionary containing JSON data of the created project

### mlops.tracking.get_project

Function retrieves an existing project from MLOPS App

**Parameters:**
        project_id: Id od the desired project, that will be retrieved from mlops app

**Returns:**
        project: dictionary containing JSON data of the project

## Experiments

### create_experiment

Function for getting projects from mlops server

Args:
    experiment_id: Id of the experiment, that will be retrieved from mlops app
    project_id: Id of the project, that the experiment comes from (optional)

Returns:
    experiment: json data of the experiment

### get_experiment

Function for creating mlops experiments

Args:
    name: Name of the created experiment
    description: Description of the created experiment (optional)
    project_id: Id of the project, that the experiment comes from (optional)

Returns:
    experiment: json data of the created experiment

## Iterations

### mlops.tracking.start_iteration

Function for creating mlops iteration

Args:
    iteration_name: name of the created iteration
    project_id: if passed id of the project, else active project_id from settings
    experiment_id: if passed id of the experiment, else active experiment_id from settings

Returns:
    Iteration.end_iteration() method output

### iteration.log_model_name

Logging model name.

Args:
    model_name: input model name

### iteration.log_path_to_model

Logging path to model.

Args:
    path_to_model: input path to model

### iteration.log_metric

Logging single metric.

Args:
    metric_name: name of the logged metric
    value: value of the logged metric

### iteration.log_metrics

Logging multiple metrics.

Args:
    metrics: dictionary of metrics

### iteration.log_parameter

Logging single parameter.

Args:
    parameter_name: name of the logged parameter
    value: value of the logged parameter

### iteration.log_parameters

Logging multiple parameters.

Args:
    parameters: dictionary of parameters

### iteration.end_iteration

End iteration and send data to API.

Returns:
    iteration: json data of created iteration
