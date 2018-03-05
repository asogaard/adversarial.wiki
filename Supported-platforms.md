The code has been checked and found to work on the following operating systems: macOS 10.13 High Sierra (local) and Scientific Linux 6/7 (lxplus/Eddie3), CentOS 7 (lxplus7), and in the Amazon Elastic Compute Cloud.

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

## Amazon Elastic Computing Cloud

Amazon Elastic Compute Cloud (Amazon EC2) is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web-scale cloud computing easier for developers.

Main video describing the setup of the service is available [here](https://www.youtube.com/watch?v=1Eh1uxLyXJ8).
More tutorials [here](https://aws.amazon.com/getting-started/tutorials/).

### Sign-in

Password and MFA code (recommended). Google authenticator app can be used.

### Recommended Instances

P2 instances, designed for general-purpose GPU compute applications using CUDA and OpenCL, are ideally suited for high performance deep learning algorithms:
https://aws.amazon.com/ec2/instance-types/p2/

### Settings and Main Actions

git is not installed by default. To install it do: 
```bash
sudo yum install git
```

#### Accessing to the Virtual Machine

This is described carefully in the posted video, but here is how it will look like.

After generating a key.pem execute the following:

```bash
ssh -i /path/key.pem ec2-'user'@'DNS-machine'
```

first time an error may occur:
**Permissions 0644 for './key.pem' are too open**

To solve it just change the permissions of the key: 
```bash
sudo chmod 400 key.pem
```

### Rsync

Allows to transfer large files from local machine to EC2.
e.g: transferring data.h5 (input file):

```bash
time rsync -rz -e "ssh -i ./key.pem" --rsync-path="sudo rsync" data.h5 ec2-'user'@'DNS-machine':/path/dir
```

Or you can use scp:

```bash
scp -i ./key.pem ec2-'user'@'DNS-machine':/path/to/file /path/to/dir
```

### Copy from s3 to ec2

From a EC2 instance execute:

```bash
aws s3 cp s3://'bucket-name'/data.h5 /path/to/ec2/dir
```

The following [link](https://optimalbi.com/blog/2016/07/12/aws-tips-and-tricks-moving-files-from-s3-to-ec2-instance/) creates a policy in order to allow s3-ec2 communication. This need to be done first.

