The code has been checked and found to work on the following operating systems: macOS 10.13 High Sierra (local) and Scientific Linux 6/7 (lxplus/Eddie3), and CentOS 7 (lxplus7).

**Notice:** Although supported, it is not recommended to perform any substantial training on lxplus or on your personal computer, since they are (likely) not suited for the heavy computations required.


## Eddie3 compute cluster

Main wiki page describing the cluster is available [here](https://www.wiki.ed.ac.uk/display/ResearchServices/Eddie). As Eddie3 provides compute nodes with up to 8 Nvidia Telsa K80 GPUs, this is a recommended environment for training the networks.

### Interactive sessions

To perform interactive test, log in to nodes with specific a parallel environment and configuration. This is done like e.g.

```bash
$ qlogin -pe sharedmem 4 -l h_vmem=10G # CPU running
$ qlogin -pe gpu 4       -l h_vmem=10G # GPU
```

where the integer argument to the parallel environment argument (`-pe`) is the
number of CPUs/GPUs requested, and the value of the `h_vmem` is the requested
amount of memory per CPU. The `gpu` parallel environment provides one CPU for
each requested GPU.

### Submitting jobs

To submit jobs to batch, do
```bash
$ ./submit.sh
```
which will submit data staging, training/evaluation, and finalisation jobs, in
that order. Use `TAB` to auto-complete and see available command-line arguments.