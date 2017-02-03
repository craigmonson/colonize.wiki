
This article describes the various commands and options found in Colonize. Most commands mirror the commands found within Terraform itself (plan, apply, destroy), in order to provide parity with current Terraform workflows. Additional commands are provided to help build Colonize [[Configuration]] and project structures (i.e. [[Branches & Leafs]]).


* [init](#init)
* [generate](#generate)
* [prep](#prep)
* [plan](#plan)
* [apply](#apply)
* [destroy](#destroy)
* [clean](#clean)


## init
The `init` command is used to initialize a new Colonize project. By default, it will launch an interactive process to assist in configuring Colonize. After the process has run, a Colonize configuration file, `.colonize.yaml`, will have been created, an environment directory will have been created, and a build order file will have been created. If the user opts to create their project with 1 or more environments, then environment `.tfvars` files will be created for each of the specified environments. It is possible to skip the interactive process if the default values are acceptible, making the intialization process much quicker and scriptable.

**Usage:**

```colonize init [flags]```

**Optional Flags:**

**--accept-defaults**: use this flag to automatically accept all default configuration values, skipping the interactive setup<br/>
**--environments string**: use this flag accompanied with a comma-separated list of environment names to create the project with.

> **NOTE**: If neither flag is used, then the user will be prompted for a list of environments during the interactive initialization process.


### Examples
The following gives a few examples of ways that the `init` command can be executed.

**Ex 1. Interactive Process**
```
$ colonize init
/ -- snip -- /
Enter 'environments_dir' [env]:
Enter 'base_environment_ext' [default]:
Enter 'combined_vals_file' [_combined.tfvars]:
Enter 'combined_vars_file' [_combined_variables.tf]:
Enter 'combined_derived_vals_file' [_combined_derived.tfvars]:
Enter 'combined_derived_vars_file' [_combined_derived.tf]:
Enter 'combined_tf_file' [_combined.tf]:
Enter 'combined_remote_config_file' [_remote_setup.sh]:
Enter 'remote_config_file' [remote_setup.sh]:
Enter 'derived_file' [derived.tfvars]:
Enter 'vals_file_env_post_string' [.tfvars]:
Enter 'branch_order_file' [build_order.txt]:
/ -- snip -- /
Provide a comma-separated list of environment names to initialize []:
/ -- snip -- /
Enter 'yes' to accept this configuration: yes
/ -- snip -- /
Completed successfully!
$ tree
.
├── .colonize.yaml
├── build_order.txt
└── env
```


**Ex 2. Automatically Accept All Defaults and Create Environments**

```
$ colonize init --accept-defaults --environments dev,test,prod
$ tree
.
├── .colonize.yaml
├── build_order.txt
└── env
    ├── dev.tfvars
    ├── prod.tfvars
    └── test.tfvars
````


## generate


## prep


## plan


## apply


## destroy


## clean