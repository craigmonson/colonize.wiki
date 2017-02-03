
This article describes the various commands and options found in Colonize. Most commands mirror the commands found within Terraform itself (plan, apply, destroy), in order to provide parity with current Terraform workflows. Additional commands are provided to help build Colonize [[Configuration]] and project structures (i.e. [[Branches & Leafs]]).

**Command List**
* [init](#init)
* [generate](#generate)
* [prep](#prep)
* [plan](#plan)
* [apply](#apply)
* [destroy](#destroy)
* [clean](#clean)


## init
The `init` command is used to initialize a new Colonize project. By default, it will launch an interactive process to assist in configuring Colonize. It is possible to skip the interactive process if the default values are acceptable, making the initialization process much quicker and scriptable. After the process has run, the following can be expected:

* a .colonize.yaml file will have been created
* an environment directory will have been created
* a build order file will have been created
* if environment names were specified:
  * a .tfvars file for each specified environment will be created inside the `environment directory`


**Usage:**

```colonize init [flags]```

**Optional Flags:**

**--accept-defaults**: use this flag to automatically accept all default configuration values, skipping the interactive setup<br/>
**--environments string**: use this flag accompanied with a comma-separated list of environment names to create the project with.

> **NOTE**: If neither flag is used, then the user will be prompted for a list of environments during the interactive initialization process.


## generate
The `generate` command has several sub-commands that are used to perform actual work. Just running `generate` will not perform any action.

**Usage:** 

```colonize generate [command]```


### generate branch
The `branch` sub-command of `generate` is used to generate a Colonize Branch, see [[Branches & Leafs]]. Upon execution, the following can be expected:

* a new branch directory will have been created
* the new branch name will be added to the current branch's build order file
* if the current branch has environment .tfvars files
  * the new branch will get empty versions of those same .tfvars files inside its environment directory
* if a list of leaf names are supplied
  * each leaf will be generated under the new branch, see [generate leaf](#generate-leaf)


**Usage:**

```colonize generate branch <name> [flags]```

**Optional Flags:**

**-l, --leafs**: A comma-separated list of leaf names to generate under the new Branch


### generate leaf
The `generate leaf` sub-command is used to create a leaf in the current branch. Upon execution, the following can be expected:

* a new directory with the leaf's name will be created
* a main.tf file will be generated inside the leaf's directory
* the leaf's name will be appended to the parent branch's build order file

**Usage**:

```
colonize generate leaf <name>
```


## prep
The `prep` command is the workhorse command of Colonize. It traverses the directory structure and combines all of the environment specific variable and template files, perform any variable derivations, and preps the remote setup script for execution (including any variable interpolations).

This command can be run _explicitly_ for validation of the Colonize configuration, environment, variables, remote setup script, and any interpolations. However, it is **NOT** required to run this command, as the `plan`, `apply`, and `destroy` commands will run the `prep` command _implicitly_. Another use case for running this command _explicitly_ is if you need to run Terraform commands that are not mirror inside Colonize and you need the correct environmental variables and templates to be in-place.

In addition to prepping the environment with the environment, template, and remote setup scripts, the `prep` command will also remove the `.terraform` directory and execute `terraform get -update`.

In summary, the `prep` command will perform the following:

* traverse Colonize project and build combined variable and template files
* perform and variable derivations
* prepare the remote setup script
* delete the .terraform directory
* execute `terraform get -update`

> **NOTE**: Be careful when running `prep` if you have run any vanilla Terraform commands as the `.terraform` directory **WILL** be removed.


## plan


## apply


## destroy


## clean


## Examples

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
```


**Ex 3. Generate Empty Branch**
```
$ colonize generate branch example
$ tree example
example
├── build_order.txt
└── env
    ├── dev.tfvars
    └── prod.tfvars
```

**Ex 4. Generate Branch with a Leaf**
```
$ colonize generate branch example --leafs exleaf
$ tree example
example
├── build_order.txt
├── env
│   ├── dev.tfvars
│   └── prod.tfvars
└── exleaf
    └── main.tf
```

**Ex 5. Generate Leaf**

```
$ colonize generate leaf exleaf
$ tree exleaf
exleaf
└── main.tf
```