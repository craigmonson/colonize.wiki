Colonize aims to be configurable in the way it runs and offers several configuration points for the user to be able to instruct how Colonize runs. There are 3 main areas of configuration for Colonize:

* [Colonize Config File](#colonize-configuration-file)
* [Branch Order Files](#branch-order-files)
* [Remote Setup File](#remote-setup-file)

While there are seemingly a lot of choices available, there are many defaults available and Colonize commands to assist in creating and updating these configuration files.


## Colonize Configuration File
This file, `.colonize.yaml`, is required at the root of the Colonize project. It specifies key-value pairs that essentially define what files Colonize looks for, what temporary files Colonize creates, and other generic Colonize behavior.

The current settings found within the `.colonize.yaml` file and default values are described in the table below:

| Variable                    | Default                  | Description                                                                                                                                         |
|-----------------------------|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| environments_dir            | env                      | The name of the directory in each branch that contains environment variables and configuration                                                      |
| base_environment_ext        | default                  |                                                                                                                                                     |
| combined_vals_file          | _combined.tfvars         | The name of the generated tfvars file that contains the values pulled from the environment specific tfvars files                                    |
| combined_vars_file          | _combined_variables.tf   | The name of the generated tf template with defined variable blocks for the tfvars in the `combied_vals_file`                                        |
| combined_derived_vals_file  | _combined_derived.tfvars | The name of the generated tfvars file containing derived variables values                                                                           |
| combined_derived_vars_file  | _combined_derived.tf     | The name of the generated tf template with defined variable blocks, corresponding to the variables in `combined_derived_vals_file`                  |
| combined_tf_file            | _combined.tf             | The name of the generated tf template that  contains the combined Terraform code from the environments directory and environment specific templates |
| combined_remote_config_file | _remote_setup.tf         | The rendered/derived version of the remote setup file that gets executed to configure Terraform remote state                                        |
| remote_config_file          | remote_setup.tf          | The name of the file to run variable derivation on to produce the `combined_remote_config_file`                                                     |
| derived_file                | derived.tfvars           | The name of the file that contains variables to derive values for                                                                                   |
| vals_file_env_post_string   | .tfvars                  |                                                                                                                                                     |
| branch_order_file           | build_order.txt          | The name of the file in a branch to check for execution order of Leafs and nested Branches                                                          |

> **NOTE**: In order to quickly generate the `.colonize.yaml` file with all defaults at the beginning of a project, you can use the `colonize init` command, with the `--accept-defaults` flag. This will skip the interactive process. More information on the `init` command is available on the [[Commands]] page.


## Branch Order Files


## Remote Setup File