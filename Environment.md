The preferred method to set up the python environment required to run the code is to use [Anaconda](https://conda.io/docs/), which ensures that all clones of the library are run in exactly the same environment. Alternatively, on lxplus, the centrally provided LCG environment can be used. However, this is **not supported** and will require modifying the code to accommodate package version differences.


## Anaconda

To use the custom, supported anaconda environment, simply run the
[install.sh](https://github.com/asogaard/adversarial/blob/master/install.sh) script. It (optionally) **installs conda** and
**creates the supported environments**.

### Install conda

If `conda` is not installed already, it is **done automatically** during the installation. Alternatively, you can do it manually by logging on to your preferred platform, e.g. lxplus, and doing the following:
```bash
$ wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh
$ bash Miniconda2-latest-Linux-x86_64.sh
$ # Follow the screen prompts
$ # ...
$ rm Miniconda2-latest-Linux-x86_64.sh
```
This installs the conda package manager, allowing us to setup a custom environment, common for all installations of this package. Please ensure that your system variable `PATH` points to the location of your conda installation.

### Create the conda environment(s)

The [install.sh](install.sh) script also creates two separate conda environments, `adversarial-cpu` and `adversarial-gpu`, for running the code on CPU and GPU, respectively, using the `.yml` environment snapshots in [envs/](https://github.com/asogaard/adversarial/tree/master/envs/). This ensures that all users are running in the exact same enviroment.

### Activate the environment(s)

Everytime you are starting a new shell, before running the adversarial neural network code, you should activate the installed environment by using the [activate.sh](https://github.com/asogaard/adversarial/blob/master/activate.sh) script.

```bash
$ source activate.sh cpu  # For running on CPU
$ source activate.sh gpu  # -              GPU
```
To deactivate the environment, do:
```bash
$ source activate.sh unset  # or
$ source deactivate
```


## LCG

On lxplus, the centrally provided SWAN LCG environment can used to set up most
of the required python packages, although generally older versions of
these. However, this is **not supported** and version conflicts are very likely
to occur. Should you wish to try it out anyway, it can be set up using:
```bash
$ source activate.sh lcg
```
with no installation required.
