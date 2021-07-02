## Overview


This is a broad but non-exhaustive ownership graph of the major classes within the TileDB-ML.


## API

TileDB-ML uses the TileDB Python API for the time being, which is provided below:

Python API: https://github.com/TileDB-Inc/TileDB-Py

In the current version, we support two main APIs. The first one concerns the models while the second one the data. For the former, we provide the class `TileDBModel`, which includes all TileDB model storage functionalities. Such functionalities can be storing/loading a model from the model registry and previewing its contents. For the latter, we provide a Data API for loading either sparse or dense 
data from TileDB directly to well known ML-Frameworks such as Tensorflow, Pytorch.


## Models
![BaseModel](https://raw.githubusercontent.com/wiki/TileDB-Inc/TileDB-ML/images/model_inheritance.png)
The `models` are located within `tiledb/ml/models`. The current version supports integrations for 3 of the most used and well known machine learning frameworks (`Tensorflow`, `Pytorch`, `Sklearn`) and of course this list will get bigger as the project is being developed. 

### TileDBModel
![BaseModel](https://raw.githubusercontent.com/wiki/TileDB-Inc/TileDB-ML/images/basemodel.png)
`TileDBModel` is an abstract class for saving and loading machine learning models as TileDB arrays. It is a base class and is inherited by all framework-specific classes. It provides also the  ability to interact with TileDB-Cloud and store(load) models there(from there). You can find more details on the TileDB-Cloud operability in the Cloud section below.

   #### `PyTorchTileDBModel`
![BaseModel](https://raw.githubusercontent.com/wiki/TileDB-Inc/TileDB-ML/images/pytorch_model.png)

   #### `SklearnTileDBModel`
![BaseModel](https://raw.githubusercontent.com/wiki/TileDB-Inc/TileDB-ML/images/sklearn_model.png)

   #### `TensorflowTileDBModel`
![BaseModel](https://raw.githubusercontent.com/wiki/TileDB-Inc/TileDB-ML/images/tf_model.png)

## Readers

The Data API is located within the sub-package `tiledb.readers`. The current version supports again the integration with 3 machine learning frameworks. `Sklearn` integration is straight-forward since the used data can be just in `numpy` format. We provide 2 integrations for `Pytorch` and `Tensorflow`. In all frameworks we support both dense and sparse data. The dense case is straight-forward as it is the kind of data that most of us are familiar with. In addition though we also utilise the capabilities of `TileDB` to store and process efficiently sparse data. In both cases we provide a `Dataset` generator based on data, which are stored as `TileDB` arrays. These `Datasets` are in the expected format for each framework and can directly be fed to machine learning pipelines aiming either to model training or model inference. For the sparse case we also use the sparse libraries of these frameworks (Pytorch, Tensorflow), which in some cases are still under experimentation, but this way we make sure that materialisation of sparse data will happen as late as possible or even not at all. This way we utilise the sparsity of data, not only for loading but also for processing.

### TensorflowTileDBSparseDataset
![BaseModel](https://raw.githubusercontent.com/wiki/TileDB-Inc/TileDB-ML/images/tf_datasparse.png)
`TensorflowTileDBSparseDataset`: implements all functionality needed to load data from TileDB directly to the Tensorflow Data API, by employing generators using **Sparse Tensors**.
### TensorflowTileDBDenseDataset
![BaseModel](https://raw.githubusercontent.com/wiki/TileDB-Inc/TileDB-ML/images/tf_datadense.png)
`TensorflowTileDBDenseDataset`: implements all functionality needed to load data from TileDB directly to the Tensorflow Data API, by employing generators using **Tensors**.
## Cloud

TileDB-ML has a close connection with our TileDB-Cloud product. Thus, TileDB-ML can be used to store your models in cloud, performing this way as a model registry platform and taking advantage of all its features (e.g. Time-Travelling, Versioning, State, etc..). You can load data and models that are stored as TileDB arrays. It also enables you to run your code on `Jupyter notebooks` by creating your own machine learning UDFs. Upon release we will add further information and step-by-step guidelines on how to navigate through the UI.

You can natively store and load models and data from `TileDB-Cloud` by using the cloud flavour of the project. We provide many alternative installations according the machine learning framework that you want to utilise.

As mentioned in the [README.md](https://github.com/TileDB-Inc/TileDB-ML#readme)  you can install TILEDB-ML as:

```
pip install -e .[tensorflow_cloud]
```

if `tensorflow` is your preferred machine learning framework.

***

Then you will able to utilise the integration with TileDB-Cloud
You can find examples of use in the form of `jupyter notebooks` under `/examples/cloud`.

The general design requires to have a TileDB-Cloud, which you can easily create following the documentation's [instructions](https://docs.tiledb.com/cloud/tutorials/start-here) 

After signing up you will be provided with a `TILEDB_USER_NAME` and a `TILEDB_PASSWD`

Storing a model in TileDB-Cloud follows the same API calls and (thus design) as in the local store case, with the slight difference that you will need to provide a namespace and a TileDB context, which in its turn establishes the communication with TileDB Cloud.

```
tiledb_model = TensorflowKerasTileDBModel(uri=uri, namespace=TILEDB_USER_NAME, ctx=ctx, model=model)

```

## Examples

