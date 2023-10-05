= Use the Ansible Builder

image::https://github.com/redhat-adoption-practice/wiki/blob/main/images/builder.png["builder",300,300,float="left",role="center"]

Using Ansible Builder facilitates the creation and management of Ansible execution environments. Ansible Builder is a command-line tool that allows you to package Ansible content, including playbooks, roles, and collections, along with their dependencies, into containerized execution environments.

- *Understanding execution environments*: Familiarize yourself with the concept of execution environments in Ansible. Understand that execution environments encapsulate Ansible content and its dependencies, ensuring consistent and isolated runtime environments.

- *Building execution environments*: Use Ansible Builder to create execution environments based on your project requirements. Specify the desired Ansible version, dependencies in the build configuration, and external dependencies such as Python libraries or system packages.

- *Managing execution environments*: Maintain a version control system for your execution environment definitions to track changes and ensure reproducibility. Regularly update and rebuild your execution environments to incorporate updates, security patches, and dependency changes.

- *Integrating with deployment pipelines*: Incorporate Ansible Builder into your CI/CD pipeline to automate the creation and deployment of execution environments.

- *Sharing execution environments*: Share and distribute your execution environments across your organization to promote collaboration and code reuse.

- *How to start*:

{cust} can easily get started with the `ansible-builder` tool on any {rhel} 9 host that has a valid {aap} subscription attached to the host.

Begin by validating the {aap} repo is enabled and install the ansible-builder tool:

.Commands to enable repo and install ansible-builder
[source,shell]
----
$ dnf install --enablerepo=ansible-automation-platform-2.4-for-rhel-9-x86_64-rpms ansible-builder
$ dnf install ansible-builder
----

[NOTE]
====
Once the tool is installed, it can be called from the command line by typing `ansible-builder.`
====

== Writing a Definition File

Create a new directory workspace and initialize the definition file by specifying version 3, released with {aap} 2.4.

In this example, we are creating a directory called `ee-netcommon-minimum` to create a custom execution environment to support a playbook that executes a telnet module.

.Create working directory and initial the definition file
[source,shell]
----
$ mkdir ee-netcommon-minimum; cd
$ echo "version: 3
.
.
." > execution-environment.yml
----

The `execution-environment.yml` yaml file we created is the *definition file* we define that the `ansible-builder` tool uses to create the execution environment image.

[NOTE]
====
In the world of Ansible Builder, the "definition" is a YAML file that outlines the **Execution Environment's** Collection-level dependencies, base image source, and overrides for specific items within the Execution Environment.

The `ansible-builder build` command takes the definition file as an input and outputs the build context necessary for creating an Execution Environment image, which it then uses to build. That same build context can consistently rebuild the Execution Environment image elsewhere, which enables users to create distributable working environments for any Collections.
====

To complete the *definition file* specify:

. **additional_build_files**: Specifies files to be added to the build context directory. During any build stage, these can then be referenced or copied by `additional_build_steps.`
. **additional_build_steps**: Specifies custom build commands for any build phase. These commands will be inserted directly into the build instruction file for the container runtime (e.g., Containerfile or Dockerfile).
. **build_arg_defaults**: Specifies default values for build args as a dictionary.
. **dependencies**: Specifies dependencies to install into the final image, including `ansible-core,` `ansible-runner,` `Python packages, ``system packages`, and `Ansible Collections.`
. **images**: Specify the base image to be used. At a minimum, you **MUST** specify a source, image, and tag for the base image.
. **options**: A dictionary of keywords/options that can affect builder runtime functionality.
. **version**: An integer value that sets the schema version of the execution environment definition file.

Below is a simple example of the content that would be in a definition file:

.execution-environment.yml definition file
[source,yaml]
----
---
# execution-environment.yml
version: 3

images:
  base_image:
    name: registry.redhat.io/ansible-automation-platform-24/ee-minimal-rhel8:latest

dependencies:
  galaxy: requirements.yml
  python: requirements.txt
  system: bindep.txt

additional_build_steps:
  prepend: |
    RUN pip3 install --upgrade pip setuptools
  append:
    - RUN ls -la /etc
----

In the dependencies section of the definition file above, the `galaxy` parameter points to the file that lists the collections to install inside the execution environment; usually, the file name is `requirements.yml.` The `python` parameter points to the file that lists the Python packages to install; usually, the file name is `requirements.txt.` The `system` parameter points to the file that lists the packages to install, usually the preferred file name is `bindep.txt.`

Below is an example of what might be contained in a `requirements.yml` file

.requirements.yml file
[source,yaml]
----
---
collections:
  - redhat.openshift
----

The `requirements.txt` file might contain the following content:

.requirements.txt file
[source,pip]
----
awxkit>=13.0.0
boto>=2.49.0
botocore>=1.12.249
boto3>=1.9.249
openshift>=0.6.2
requests-oauthlib
----

The `bindep.txt` requirements file specifies cross-platform requirements, if there are any. These get processed by `bindep.txt` and then passed to any package manager. An example of the content of a `bindep.txt` file is below:

.bindep.txt file
[source,pip]
----
subversion [platform:rpm]
subversion [platform:dpkg]
----

Additional commands may be specified in the `additional_build_steps` section to be executed before the main build steps (`prepend`) or after (`append`). The syntax needs to be either a multi-line string or a list.

== Start the Build

Create an execution environment image by running `ansible-builder build -f execution-environment.yml --tag demo_ee_image,` once it is completed, it produces an image locally that we can manage. The below command shows how to list local images and tag our new image with a friendly name. Then open a terminal from inside the image and list the collections available.

.Validate the output
[source,shell]
----
$ podman images
$ ansible-builder build -t local/netcommon-ee
$ podman tag localhost/ansible-execution-env localhost/netcommon-ee
$ podman run -it localhost/ansible-execution-env bash
$ ansible-galaxy collection list
----

Now with the image we created locally, create or update the `ansible.cfg` file to reflect a private automation hub, following the example below specify:

. galaxy - list of galaxy_servers that are defined
. galaxy_server - definition of server URL and authentication

.Update ansible.cfg
[source,cfg]
----
#ansible.cfg

[galaxy]
server_list = automation_hub

[galaxy_server.automation_hub]
url=https://cloud.redhat.com/api/automation-hub/
auth_url=https://sso.redhat.com/auth/realms/redhat-external/protocol/openid-connect/token
token=<A VALID REDHAT TOKEN>
----

Expand the capabilities of *ansible-builder* by adding the following to the *definition file*

.Add ansible.cfg to the definition file
[source,yaml]
----
---
# execution-environment.yml
version: 3

images:
  base_image:
    name: registry.redhat.io/ansible-automation-platform-24/ee-minimal-rhel8:latest

dependencies:
  galaxy: requirements.yml
  python: requirements.txt
  system: bindep.txt

additional_build_files:
  # copy arbitary files next to this EE Definition into the build context - we can refer to them later
  - src: files
    dest: configs

additional_build_steps:
  prepend_galaxy:
    - COPY _build/configs/ansible.cfg /etc/ansible/ansible.cfg
----

Another trick is to turn off SSL errors during development and testing, which can be achieved by adding the _build_arg_defaults_ section to the *definition file* for the execution environment being customized.

.Bypass SSL error for testing
[source,yaml]
----
---
# execution-environment.yml
version: 3

images:
  base_image:
    name: registry.redhat.io/ansible-automation-platform-24/ee-minimal-rhel8:latest

dependencies:
  galaxy: requirements.yml
  python: requirements.txt
  system: bindep.txt

additional_build_files:
  # copy arbitary files next to this EE Definition into the build context - we can refer to them later
  - src: files
    dest: configs

additional_build_steps:
  prepend_galaxy:
    - COPY _build/configs/ansible.cfg /etc/ansible/ansible.cfg

build_arg_defaults:
  ANSIBLE_GALAXY_CLI_COLLECTION_OPTS: '--ignore-certs'
----

Again, tagging the image for release to be pushed to a remote image repository is possible. Log in to the image registry below, and push the image to Quay.

.Podman tag
[source,shell]
----
$ podman login
$ podman tag localhost/ansible-execution-env localhost/netcommon-hub-ee
----

== Distributing

Execution Environment build contexts (as well as the containers built from them) can be easily shared via public or private registries.
This workflow process allows users to automate tasks that were once more manual (e.g., container images can be scanned and rebuilt automatically when vulnerabilities are discovered inside).  The build context, generated when we ran the `ansible-builder` command, can be committed to source control and utilized later without needing an Ansible Builder, locally or on another system.

.Push image to Automation hub
[source,shell]
----
$ podman push quay.io/netcommon-hub-ee
----

That is it; now we have a minimal execution environment image to support the playbook that runs the telnet module. This image can be shared among teams for further development or use.