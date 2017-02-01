
One of the key pieces of functionality that Colonize provides is the ability to easily drive hierarchal templating. The mechanism by which this is done is through the concept of Branches & Leafs.

## Leafs

Leafs are endpoints in the directory tree and should contain all functional Terraform code. A leaf is defined by a single directory inside your Colonize project, that contains one or more Terraform templates (i.e. `.tf` files). They can also contain additional variables files (i.e. `.tfvars` files).

* A Leaf **MUST** be an endpoint. You cannot have nested leafs or [Branches](#Branches) nested inside of a Leaf. 
* Executing a Colonize command at the Leaf level, will **ONLY** execute that single Leaf's Terraform code.


## Branches

Branches are organizational structures that should contain absolutely **NO** functional Terraform code. A Branch should only contain configuration, [Leaf](#leafs) endpoints, and nested Branches. 

* A Branch must have an environment directory and a build order file, as configured in `.colonize.yaml`
* A Branch can have any number of Leafs or nested Branches
* The root of a Colonize project is considered a branch
* Executing a Colonize command at the Branch level, will walk the project structure starting at that Branch and execute **ALL** Leafs in the order described inside the build order files


## Example Structures

This section defines some sample directory structures and will point out the differences between Branches and Leafs.


### Single Top-Level Branch

This example shows a simple configuration, where the project only needed to define security groups and some EC2 instances.

```
.
├── .colonize.yaml
├── build_order.txt
├── env
│   ├── dev.tfvars
│   ├── prod.tfvars
│   ├── provider.tf
│   ├── remote_setup.sh
│   ├── security_groups_remote.tf
│   └── test.tfvars
├── instances
│   └── main.tf
└── security_groups
    ├── main.tf
    ├── only.tf.dev
    ├── only.tf.prod
    └── only.tf.test
 ```

The only Branch defined in this example is the project root. This is sometimes referred to as the top-level branch. It contains the build order file (`build_order.txt`) and the environments directory (`env`) It also contains 2 Leafs, `instances` and `security_groups`. There is no functional Terrafrom code.

The Leafs in this example are the directories `instances` and `security_groups`. These are endpoints to the directory structure and they contain our functional code (i.e. `.tf` files). Executing a Colonize command in either of these directories would result in only that Leaf executing.

Assume the `build_order.txt` file contains the following:
```
security_groups
instances
```

Now, if you execute a Colonize command at the top level, it would first run for the `security_groups` Leaf and then the `instances` Leaf.


### Nested Branch Example

Now, let's look at another example, except we will have nested Branches, this time

```
.
├── .colonize.yaml
├── app
│   ├── build_order.txt
│   ├── database
│   │   └── main.tf
│   ├── env
│   │   ├── nonprod.tfvars
│   │   ├── prod.tfvars
│   │   ├── security_groups.tf
│   │   └── vpc.tf
│   ├── instances
│   │   └── main.tf
│   └── security_groups
│       ├── main.tf
│       ├── only.tf.nonprod
│       └── only.tf.prod
├── build_order.txt
├── env
│   ├── nonprod.tfvars
│   ├── prod.tfvars
│   ├── provider.tf
│   └── remote_setup.sh
└── vpc
    ├── main.tf
    ├── subnets.tf.nonprod
    └── subnets.tf.prod
```

As in the previous example, the project root defines our top-level Branch, as it contains the `env` directory and the `build_order.txt` file. It also contains 2 additonal directories; `app` and `vpc`.

The `vpc` directory contains functional Terraform code (i.e. `main.tf`) and is and endpoint, so it is clearly a Leaf. The `app` directory, however, contains additional structure, including the `env` directory and `build_order.txt` file. This makes it a Branch itself, nested under the top-level Branch.  Inspecting the `app` Branch further, it contains 3 Leafs of its own; `database`, `instances`, and `security_groups`. 


As with the previous example, executing a Colonize command inside a single Leaf, will only execute that specific Leaf. Executing a Colonize command inside the `app` branch, will use the `build_order.txt` file to execute the Leafs in order.

For example, the `app/build_order.txt` file might contain the following to execute the following order: `security_groups`, `database`, then `instances`.
```
security_groups
database
instances
```

What happens when executing a Colonzie from the top-level Branch, then? This again, will take into account the `build_order.txt` file. For example:
```
vpc
app
```

This will result in the following execution order: `vpc`, `app/security_groups`, `app/database`, and finally `app/instances`. When executing a nested Branch, Colonize will use that Branch's build order file to execute all of its Branches in-order. 

