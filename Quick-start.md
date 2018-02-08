# Quick start
To get running on any supported platform, do the following in a clean shell:

## Set up package

```bash
$ git clone git@github.com:asogaard/adversarial.git
$ cd adversarial
$ source install.sh
$ source activate.sh
$ pip install -e .  # To be confirmed; may need to be done in each conda environment.
```
This installs the supported conda environments and activates the one for CPU running.

## Stage some data

```bash
$ source scripts/get_data.sh
```

If run elsewhere than lxplus, this will download a 1.4GB HDF5 data file.

## Test run

```bash
$ python -m run.adversarial.train --help
$ python -m run.adversarial.train --train --tensorflow
```

This shows the supported arguments to the [run/adversarial/train.py](https://github.com/asogaard/adversarial/blob/master/run/adversarial/train.py) script, and starts training using the TensorFlow backend. Several scripts — for training, testing, and optimisation — are available in the run/ directory and can be run either as modules or as scripts. Tab-completion will be enabled for all of them.