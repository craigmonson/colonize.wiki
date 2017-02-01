
The key features in _WHY_ one might want to use Colonize are defined:

* [Hierarchical Approach to Structuring Terraform Projects](#hierarchical-templates)
* [Focus on Resource Isolation Through Environments](#environment-isolation)
* [Automatic Management of Remote State](#remote-state-management)
* [Intuitive Command Line Execution](#intuitive-execution)
* [CICD Friendly](#cicd-friendly)
* [Free and Open](#free-and-open)


## Hierarchical Templates


## Environment Isolation


## Remote State Management
Remote state quickly becomes a desirable feature of Terraform, as it allows for a single record of truth to be stored in some remote location, such as Amazon S3. This is especially useful in cases where multiple developers are working on a single code base. Using vanilla Terraform requires developers to execute `terraform remote state` commands to push/pull remote state and attempt to keep their local state files in sync with the remote state. This can become a chore as organizations may wish to isolate remote state files based on environments, as a developer would then need to reconfigure the remote state as they switch between environments.

Colonize offers a simple way to interpolate Terraform variables into the `terraform remote state` commands, via a base script stored in a project's `environment directory`. This script is constructed and executed each Colonize run, to ensure that remote state is always configured and the remote state file is always in sync with the current state of the infrastructure. The ability to use interpolated variables from your projects `*.tfvars` files allows for 1-time setup to handle any kind of state file isolation requirements.

_Learn more on the [[Configuration]] wiki._


## Intuitive Execution


## CICD Friendly


## Free and Open
Colonize is 100% free and open sourced under the [MIT License](https://opensource.org/licenses/MIT). We value [the open source way](https://opensource.com/open-source-way) and welcome and encourage anyone who wishes to contribute to the Colonize project and community.

_Learn more on the [[How to Contribute]] wiki._