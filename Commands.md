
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

* A `.colonize.yaml` file will have been created
* An `environment directory` will have been created
* A `build order` file will have been created
* If environment names were specified:
  * A `.tfvars` file for each specified environment will be created inside the `environment directory`


**Usage**

```
colonize init [flags]

Flags:
--accept-defaults      accept all default values & skip the interactive setup
--environments string  a comma-separated list of environment names to create

```

> **NOTE**: If neither flag is used, then the user will be prompted for a list of environments during the interactive initialization process.


## generate
The `generate` command has several sub-commands that are used to perform actual work. Just running `generate` will not perform any action.



### generate branch
The `branch` sub-command of `generate` is used to generate a Colonize Branch, see [[Branches & Leafs]]. Upon execution, the following can be expected:

* A new `Branch directory` will have been created
* The new `Branch name` will be added to the current Branch's `build order file`
* if the current `Branch` has environment `.tfvars` files
  * The new `Branch` will get empty versions of the `.tfvars` files inside its `environment directory`
* If a list of `Leaf` names are supplied
  * Each `Leaf` will be generated under the new `Branch`, see [generate leaf](#generate-leaf)


**Usage**

```
colonize generate branch <name>; [flags]

Flags:
-l, --leafs   A comma-separated list of leaf names to generate under the new Branch
```


### generate leaf
The `generate leaf` sub-command is used to create a leaf in the current branch. Upon execution, the following can be expected:

* a new directory with the leaf's name will be created
* a main.tf file will be generated inside the leaf's directory
* the leaf's name will be appended to the parent branch's build order file

**Usage**

```
colonize generate leaf <name>;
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


**Usage**
```
colonize prep --environment <env>

Flags:
-e, --environment string    (required) prep for the supplied environment
```


## plan
The `plan` command essentially wraps the Terraform `plan` command, extending it to run in the environment isolation that Colonize provides. Additionally, remote setup scripts will be run (unless skipped) in order to ensure local state and remote state are in sync before the `plan`. The `plan` command executes in the following order:

* Implicit execution of the `prep` command
* If `--skip_remote` flag is not supplied
  * Execute `remote setup script`
* Execute Terraform's plan command

**Usage**
```
colonize plan --environment <env> [flags]

Flags:
-e, --environment string    (required) prep for the supplied environment
-r, --skip_remote           skip remote setup
```


## apply
The `apply` command essentially wraps the Terraform `apply` command, extending it to run in the environment isolation that Colonize provides. Additionally, remote setup scripts will be run (unless skipped) in order to ensure local state and remote state are in sync before the `apply` and that the remote state is updated after the `apply`. Even though `apply` can be run without `plan` being run first, it is recommended to always run `plan` prior to `apply` so that resources are not inadvertently destroyed.

The `apply` command executes in the following order:

* Implicit execution of the `prep` command
* If `--skip_remote` flag is not supplied
  * Execute `remote setup script`
* Execute Terraform's apply command
* If `--skip_remote` flag is not supplied
  * Push remote state
* If `--skip_remote` and `--remote-state-after-apply` are supplied
  * Push remote state



**Usage**
```
colonize apply --environment <env> [flags]

Flags:
-e, --environment string        (required) prep for the supplied environment
-r, --skip_remote               skip remote setup
-a, --remote-state-after-apply  push remote state after apply has run
```

> **NOTE**: It is useful to run the `--skip_remote` and `--remote-state-after-apply` flags on the first execution of your Terraform templates if you are managing a remote state source with Terraform, such as an AWS S3 bucket. This avoids errors trying to pull state before the bucket exists, but will still update the remote state after the apply has been run.


## destroy
The `destroy` command essentially wraps the Terraform `destroy` command, extending it to run in the environment isolation that Colonize provides. Additionally, remote setup scripts will be run (unless skipped) in order to ensure local state and remote state are in sync before the `destroy`. The `destroy` command executes in the following order:

* Implicit execution of the `prep` command
* If `--skip_remote` flag is not supplied
  * Execute `remote setup script`
* Execute Terraform's destroy command

**Usage**
```
colonize destroy --environment <env> [flags]

Flags:
-e, --environment string    (required) prep for the supplied environment
-r, --skip_remote           skip remote setup
```


## clean
The `clean` command is used to clean a Colonize project. This will remove all artifacts that Colonize generates as well as the `.terraform` directory, and any Terraform plan files.

* Deletes Colonzie artifacts (i.e. combined variables and templates files)
* Deletes Terraform artifacts (i.e. `.tfplan` files)
* Deletes `.terraform` directory

**Usage**
```
colonize clean
```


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

**Ex 6. Prep [dev] Environment***
```
$ colonize prep --environment dev
```

**Ex 7. Plan [dev] Environment***
```
$ colonize plan --environment dev
```

**Ex 8. Plan [dev] Environment and Skip Remote Sync**
```
$ colonize plan --environment dev --skip_remote
```

**Ex 9. Plan [dev] Environment***
```
$ colonize apply --environment dev
```

**Ex 10. Apply [dev] Environment and Skip Remote Sync but Push Remote State Afterwards**
```
$ colonize apply --environment dev --skip_remote --remote_state_after_apply
```

**Ex 11. Destroy [dev] Environment**
```
$ colonize destroy --environment dev
```

**Ex 12. Clean the Project**
```
$ colonize clean
```