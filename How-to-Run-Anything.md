Note: last edit Feb 18, 2019

# Overview
## Preparing Datasets

All data for the experiments can be derived from several sources.

### DGSM
For DGSM, the original polar scans are stored under
```
deepsm/experiments/dataset/dgsm/polar_scans
   /polar_scans_freiburg
   /polar_scans_saarbrucken
   /polar_scans_stockholm
```
Three are two resolution levels for each building, `56x21` and `32x8`. These polar scans are compressed and stored on Google Drive:

- [polar_scans_saarbrucken.tar.gz](https://drive.google.com/open?id=1Vhsn-rqbvK8UAjqOZhkLzQNaq3QQ3UzK)
- [polar_scans_stockholm.tar.gz](https://drive.google.com/open?id=1-jLycOuEB3Iv1ne8wfczEYO30Pfcbr-l)
- [polar_scans_freiburg.tar.gz](https://drive.google.com/open?id=1VJF4cKNrDI1169mJvKRD_BBgNtr4CTgp)

After extracting these files to the appropriate locations, we now generate the data in the format
usable by the DGSM training pipeline. This requires the `make_data.py` script. The resulting
data will be stored under
```
deepsm/experiments/dataset/dgsm/experiment_data
```
Example:
```
./make_data.py -d Stockholm -k SIMPLE --dim 56x21 DGSM_SAME_BUILDING
```
This will generate data for DGSM experiments on Stockholm building for all floor combinations, using 56x21 polar scans.

Usage:
```
./make_data.py -h
usage: make_data.py [-h] [-d DB_NAME] [-k CATG_TYPE] [--dim DIM] what

Make data for experiments

positional arguments:
  what                  what data you want to make available constants:
                        (DGSM_SAME_BUILDING, DGSM_ACROSS_BUILDINGS)

optional arguments:
  -h, --help            show this help message and exit
  -d DB_NAME, --db_name DB_NAME
                        e.g. Freiburg
  -k CATG_TYPE, --catg-type CATG_TYPE
                        e.g. FULL, SIMPLE, or BINARY
  --dim DIM             Dimension of polar scans. AxB where A and B are
                        numbers.
```

Format for each scan data:
```
["{building}_{room_id}", "{room_category}", array([...polar scan...]), (x_pos, y_pos)]
```


#### _Path Organization_
```
deepsm/experiments/dataset/dgsm/
    experiment_data/
        Nclasses/
            same_building/
                Stockholm/
                    real_data    [[{building}_{room_id} ... ], ... [{building#}_{seq_id} ... ] ...]
                    456-7/
                        set_defs
                    ...
                ... (freiburg, saarbrucken)
            across_buildings/
                real_data
                Stockholm_Freiburg-Saarbrucken     (stockholm for testing, freiburg saarbrucken for training)
                    set_defs
                ... (Freiburg_, Saarbrucken_)

    polar_scans/
        polar_scans_stockholm/
            32x8/
                floor4_cloudy_a1_scans.pkl
                ...
            56x21/
                floor4_cloudy_a1_scans.pkl
                ...
        ... (_saarbrucken, _freiburg)
```

### TopoMap
The dataset for topological maps is found here on the Google Drive:
- [TopoMap.tar.gz](https://drive.google.com/open?id=16Zx09aLVlJJiu0FriVtuIoKsefniCUQ-)

Simply decompress this file to the appropriate location (see below) and there is no further processing needed.

```
deepsm/experiments/dataset/topo_map/
    Freiburg/
        seq1_cloudy1/
            nodes.dat
            topo_map.png
            topo_map.yaml
        ...
    ...
```


## Results Organization

### DGSM
```
deepsm/experiments/results/dgsm/
    Nclasses/
        same_building/
            Stockholm/
                456-7/
                    1PO/
                    CR/
                    ...
                    graphs/
                        trial#/
                            {graph_id}_likelihoods.json   (graph_id == {building#}_{seq_id})
                ...
            ...
        across_buildings/
            Stockholm_Freiburg-Saarbrucken     (stockholm for testing, freiburg saarbrucken for training)
                1PO/
                CR/
                ...
                graphs/
                    {graph_id}_likelihoods.json   (graph_id == {building}_{seq_id})
            ...
```

### GraphSPN
```
deepsm/experiments/results/graphspn/
    ExperimentName/
        model/
        results/
            TestCaseName-{timestamp}/
            partition-{timestamp}/
            overall-{timestamp}
```


# DGSM Experiments

There are currently two versions of DGSM:
 - The **old** version (for IROS 2017) has one sub-SPN model per place category, trained separately with data labeled by that category.
 - The **new** version (after discriminative learning and layered dense generator were available) has a single SPN model for all classes, trained at-once using data with mixed labels.

There are two types of experiments that can be run:
### Single Building Experiments

This experiment involves a single building with _N_ floors. The DGSM is trained on _N-1_ floors and tested on the remaining one. The training data consist of polar scans on the training floors, while the testing data consist of polar scans matched to non-placeholder nodes on the topological maps for the test floor sequences. See directory structure for `deepsm/experiments/results/dgsm` on [this wiki page](https://github.com/zkytony/deep-semantic-mapping/wiki/Directory-Structure-When-I-Left-UW) if confused.

Below shows an example where the DGSM is trained on floors 4, 5, 6 of the Stockholm building, and tested on floor 7. 

- For new version of DGSM, run:
```bash
./train_test_dgsm_full_model.py DGSM_SAME_BUILDING -d Stockholm --config "{'test_case':'456-7'}"
```
- For old version of DGSM, run:
```bash
./train_test_dgsm_single_class.py DGSM_SAME_BUILDING -d Stockholm --config "{'test_case':'456-7', 'submodel_class': 'CR'}"
./train_test_dgsm_single_class.py DGSM_SAME_BUILDING -d Stockholm --config "{'test_case':'456-7', 'submodel_class': '1PO'}"
./train_test_dgsm_single_class.py DGSM_SAME_BUILDING -d Stockholm --config "{'test_case':'456-7', 'submodel_class': '2PO'}"
./train_test_dgsm_single_class.py DGSM_SAME_BUILDING -d Stockholm --config "{'test_case':'456-7', 'submodel_class': 'DW'}"
... (If there are more classes)
```

### Across Building Experiments
This experiment involves multiple buildings. The DGSM is trained on polar scans from some buildings, and tested on polar scans (matched to nodes on topological maps) of sequences in some other building(s). Right now this only works for the old version of DGSM.

Below shows an example if we want to train DGSM on Stockholm and Freiburg, and test on Saarbrucken.
```
./train_test_dgsm_single_class.py DGSM_ACROSS_BUILDINGS --config "{'test_case':'Stockholm_Freiburg-Saarbrucken', 'submodel_class':'CR'}"
./train_test_dgsm_single_class.py DGSM_ACROSS_BUILDINGS --config "{'test_case':'Stockholm_Freiburg-Saarbrucken', 'submodel_class':'1PO'}"
... (for other classes)
```

# GraphSPN Experiments

### Synthetic Experiments

Train on two buildings and test on the remaining one. Randomly select 20% nodes on the test graph to have incorrect labels, and noisify the whole graph at different levels.
```
./train_test_graphspn.py synthetic st ispn_cfg/full_train_edgerel.yaml ispn_cfg/full_test_edgerel.yaml -e NoisificationExperiment -N 5 -n 3 -hi-c "(0.5, 0.7)" -lo-c "(0.07, 0.13)" -hi-ic "(0.5, 0.7)" -lo-ic "(0.17, 0.22)" -t fullThreeP5Noise4Stockholm
```
In the above command, `train_test_graphspn.py` is the main script to run GraphSPN experiments. `synthetic` indicates the desired experiment type is synthetic. `st` means that this experiment trains template SPNs on Freiburg and Saarbrucken, and tests on Stockholm. `ispn_cfg/full_train_edgerel.yaml` and `ispn_cfg/full_test_edgerel.yaml` are path to configuration files for training and testing. `-N 5 -n 3` means we randomly select 5 graphs from the test building and perform three trials on each graph (one trial is one round of the noisification-correction process). `-hi-c "(0.5, 0.7)" -lo-c "(0.07, 0.13)" -hi-ic "(0.5, 0.7)" -lo-ic "(0.17, 0.22)"` set the noisification level. `-e` sets the experiment name, and `-t` sets the name you want to give for this execution of the experiment command.

The noisification level settings are:
```
Noise 0 (D_80=0.99, D_20=0)
-hi-c "(0.5, 0.7)" -lo-c "(0.0004, 0.00065)" -hi-ic "(0.5, 0.7)" -lo-ic "(0.17, 0.22)"

Noise 1 (D_80=0.91, D_20=0.085)
-hi-c "(0.5, 0.7)" -lo-c "(0.002, 0.008)" -hi-ic "(0.5, 0.7)" -lo-ic "(0.22, 0.40)"

Noise 2 (D_80=0.72, D_20=0.09)
-hi-c "(0.5, 0.7)" -lo-c "(0.014, 0.029)" -hi-ic "(0.5, 0.7)" -lo-ic "(0.22, 0.35)"

Noise 3 (D_80=0.43, D_20=0.092)
-hi-c "(0.5, 0.7)" -lo-c "(0.04, 0.09001)" -hi-ic "(0.5, 0.7)" -lo-ic "(0.22, 0.315)"

Noise 4 (D_80=0.43, D_20=0.15)
-hi-c "(0.5, 0.7)" -lo-c "(0.07, 0.13)" -hi-ic "(0.5, 0.7)" -lo-ic "(0.17, 0.22)"

Noise 5 (D_80=0.43, D_20=0.22)
-hi-c "(0.5, 0.7)" -lo-c "(0.17, 0.234)" -hi-ic "(0.5, 0.7)" -lo-ic "(0.13, 0.155)"
```

### Experiments with COLD data

In this type of experiment, GraphSPN takes as input the likelihoods produced by DGSM, and produce new likelihoods. The likelihoods produced by DGSM are for the categories of the nodes on the topological maps of the test sequences. The goal here is to let GraphSPN correct classification mistakes made by DGSM, since GraphSPN can leverage the place connectivity information when performing inference.

#### Single sequence
There are two commands, one for each type of DGSM experiment.
```
./train_test_graphspn.py samebuilding -h
usage: train_test_graphspn.py [-h] [-s SEED] [-e EXP_NAME] [-r RELAX_LEVEL]
                              [-t TEST_NAME] [--skip-placeholders]
                              db_name seq_id test_floor train_floors
**Always supply the --skip-placeholders option**


./train_test_graphspn.py acrossbuildings -h
usage: train_test_graphspn.py [-h] [-s SEED] [-e EXP_NAME] [-r RELAX_LEVEL]
                              [-t TEST_NAME]
                              db_name seq_id

```
#### Multiple sequences
Because Tensorflow does not automatically free up RAM after session is closed, if we run the above commands on multiple sequences, more and more GraphSPN graphs will be created and none will be freed, resulting in out-of-memory. It is possible to use `gc.collect()`, as suggested in [this issue](https://github.com/tensorflow/tensorflow/issues/14181), but at the time of developing the code, I was not aware of this solution, and opted to create a new process when running experiment for a sequence.

To run the experiment, run the following command:
```
./train_test_graphspn_colddb_multiple_sequences.py
usage: train_test_graphspn_colddb_multiple_sequences.py [-h] [-d DB_NAME]
                                                        [-s SEED]
                                                        [-e EXP_NAME]
                                                        [-t TEST_NAME]
                                                        [-r RELAX_LEVEL]
                                                        [-N NUM_TEST_SEQS]
                                                        [-P NUM_PARTITIONS]
                                                        [-l TRIAL]
                                                        [--seq-id SEQ_ID]
                                                        [--skip-placeholders]
                                                        [--category-type CATEGORY_TYPE]
                                                        [--template TEMPLATE]
                                                        what

Run instance-SPN test.

positional arguments:
  what                  what data you want to make available constants:
                        (DGSM_SAME_BUILDING, DGSM_ACROSS_BUILDINGS)

optional arguments:
  ...
  -r RELAX_LEVEL, --relax-level RELAX_LEVEL
                        Adds this value to every likelihood value and then re-
                        normalize all likelihoods (for each node)
  ...
  -l TRIAL, --trial TRIAL
  --template TEMPLATE   either VIEW, THREE, or STAR

**Always supply the --skip-placeholders option**
```
Example
```
./train_test_graphspn_colddb_multiple_sequences.py DGSM_SAME_BUILDING -d Stockholm -e Co
ldExperiment -t fullEdgeRelP5trial0 -l 0 -N 1 --skip-placeholders --template VIEW
```
This command runs the `DGSM_SAME_BUILDING` experiment in Stockholm building. The experiment
name is `ColdExperiment` and test name is `fullStarP5trial0`, which means the result will be
stored under `{results_dir}/ColdExperiment/results/{TestCase}_{timestamp}_fullStarP5trial0-{seq_id}`.
The GraphSPN will use DGSM results in trial `0` for that particular sequence, and the template is the view template.

### Gather Results
DGSM results example 
```
./gather_dgsm_stats.py DGSM_SAME_BUILDING -d Stockholm --config "{'test_case':'456-7', 'category_type':'SIMPLE'}"
```

GraphSPN results
```
$ ./gather_graphspn_stats.py -h
usage: gather_graphspn_stats.py [-h] exp_name test_case test_name

Gather stats for graphspn experiments; A test caseis located at
[ExperimentName]/[TestCase]_timestamp_[test-name]_seq_id

positional arguments:
  exp_name    Name of experiment. e.g. GraphSPNToyExperiment
  test_case   Name of test. e.g. Classification
  test_name   Name of test. e.g. mytest

optional arguments:
  -h, --help  show this help message and exit
```


# Factor Graph Experiments
Factor Graph plays the same role as GraphSPN in the hierarchical spatial knowledge representation. So factor graph experiments follows the results organization as the graph spn experiments.

Use the following script under `experiments/factor_graph`
```
./run_factor_graph_tests.py -h
usage: run_factor_graph_tests.py [-h] [-t TINY_SIZE] [-n NUM_RUNS]
                                 [-N AMOUNT_SEQS] [-d] [-crct] [-infph]
                                 [-i INFERENCE_TYPE] [-l]
                                 [-lo-c LOW_LIKELIHOOD_CORRECT]
                                 [-hi-c HIGH_LIKELIHOOD_CORRECT]
                                 [-lo-ic LOW_LIKELIHOOD_INCORRECT]
                                 [-hi-ic HIGH_LIKELIHOOD_INCORRECT] [-unif]
                                 [-v] [-seg] [-tr] [-nov]

Run factor graph test.
```
To run factor graph on top of DGSM results, use a different script. Example below:
```
./test_factorgraph.py ColdExperiment Classification fullThreeP5T0Freiburg DGSM_SAME_BUILDING

$ ./test_factorgraph.py -h
usage: test_factorgraph.py [-h] [--category-type CATEGORY_TYPE] [--skip-placeholders]
                           exp_name test_case test_name what

Use factor graphs to run the same test cases for graphspn;Test cases are
located at [ExperimentName]/[TestCase]_timestamp_[test-name]_seq_id

**Always supply the --skip-placeholders option**
```
# Frequently Used Commands
```
./gather_factorgraph_stats.py ColdExperiment Classification fullThreeP5T0Stockholm
./gather_graphspn_stats.py ColdExperiment Classification fullThreeP5T0Saarbrucken
./gather_dgsm_stats.py -d Saarbrucken DGSM_SAME_BUILDING --config "{'test_case':'234-1'}"

./test_factorgraph.py ColdExperiment Classification fullThreeP5T0Freiburg DGSM_SAME_BUILDING
```

# Generate shell scripts
For GraphSPN, DGSM and factor graphs, you can generate shell scripts which would run experiments with controlled variables more easily
### DGSM
```
./genscripts.py dgsm Stockholm
    shellscripts/params/dgsm_7classes.yaml
   ./shellscripts/ ../
   456-7 567-4 --category-type SEVEN --gpus 0 1 2 3
```
Config file `dgsm_7classes.yaml`:
```
_global:
  param_names: ['batch-size', 'learning-rate', 'update-threshold', 'balance-data']
  default_values: [200, 0.0001, 0.001, True]
  options: ['--batch-size', '--learning-rate', '--update-threshold', '--balance-data']

exp_batch_size:                                                                                                                                                                             
  param_indices: [0]                                                                                                                                                                        
  values: [[10], [200]]                                                                                                                                                                     

exp_learning_rate:                                                                                                                                                                          
  param_indices: [1]                                                                                                                                                                        
  values: [[0.00001], [0.0001], [0.001]]                                                                                                                                                    

exp_update_condition:                                                                                                                                                                       
  param_indices: [2]                                                                                                                                                                        
  values: [[0.1], [0.01], [0.001]]
```
### GraphSPN
```
./genscripts.py graphspn Stockholm
   testing Classification shellscripts/params/graphspn_7classes.yaml
   shellscripts/ ../ 456-7
  --category-type SEVEN --gpus 0 1 2 3
```
Config file `graphspn_7classes.yaml`
```
_global:
  param_name: ["template",  # type of template, e.g. VIEW, THREE or STAR                                                                                                                      
               "num_partitions",
               "epochs",  # Number of epochs to train models                                                                                                                                  
               "batch_size",  # batch size of training                                                                                                                                        
               "likelihood_thres",  # likelihood update threshold                                                                                                                             
               "train_with_likelihoods",
               "skip_placeholders",
               "random_sampling"]
  default_values: ["THREE",
                   5,
                   100,
                   200,
                   0.01,
                   True,
                   True,
                   True]
  options: ['--template', '--num-partitions', '--epochs-training',
            '--batch-size', '--likelihood-thres', '--train-with-likelihoods',
            '--skip-placeholders', '--random-sampling']


exp_template:
  param_indices: [0]
  values: [["VIEW"], ["THREE"], ["STAR"]]

exp_num_partitions:
  param_indices: [1]
  values: [[1], [3], [5], [7]]

exp_batch_size:
  param_indices: [3]
  values: [[10], [100], [200]]

exp_likelihood_thres:
  param_indices: [4]
  values: [[0.1], [0.01], [0.001], [0.0001]]
```



