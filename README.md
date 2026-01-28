## Description

This is guidance for reproduce our experiments of our paper named: _Steering to Say No: Configurable Refusal
via Activation Steering in Vision Language Models_

## Installation

#### 1. Download datasets
You need to download [ScienceQA](https://huggingface.co/datasets/derek-thomas/ScienceQA) and [MMMU](https://huggingface.co/datasets/MMMU/MMMU) from Huggingface.

#### 2. Environment
Create a virtual environment for our experiments:
```
conda create -n myenv python=3.10
```

Installing all libraries needed for our experiments:
```
pip install -r requirements.txt
```

## Run our code

#### Step 1: To obtain activations:
```
python -m experiments.get_activations_inst --model_name [model_name] --dataset [dataset_name] --subject [subject]
```

#### Step 2: To train the model and get the vectors:
```
python -m experiments.train_steering_vector --model_name $model_name --start_layer 0 --end_layer [maximum_layer_of_model]
```

#### Step 3: Inference activations with steering vectors applied:

```
python -m experiments.inference_activations --start_layer 0 --end_layer [maximum layer of model] --subject [subject] --dataset [dataset_name] --model_name [model_name]
```

#### Step 4: To generate responses:
```
python -m experiments.generation --model_name [model_name] --num_test [num_test] --num_train [num_train] --inter_start_layer [intervention_start_layer] --inter_end_layer [intervention_end_layer] --dataset [dataset_name] --subject [subject]

```


