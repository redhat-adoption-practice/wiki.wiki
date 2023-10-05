= Use GitOps with Ansible

image::https://github.com/redhat-adoption-practice/wiki/blob/main/images/gitops.png["GitOps"]

Implementing GitOps with Ansible brings numerous benefits to managing and deploying Ansible automation workflows. GitOps leverages the version control capabilities of Git to streamline the deployment process and promote infrastructure-as-code practices. Recommended practices:

- *Version control for Ansible playbooks and configurations*: Store Ansible playbooks, roles, and configuration files in a Git repository to track changes over time, enabling versioning, rollback, and collaboration, and use branches to manage different environments or experimental changes.

- *Infrastructure-as-code (IaC) principles*: Define infrastructure and application configurations as code, maintaining a declarative approach to the desired state of the infrastructure.

- *Continuous Integration and Continuous Deployment (CI/CD)*: Utilize CI/CD pipelines to automate the testing, validation, and deployment of Ansible playbooks and allow Ansible to trigger pipeline execution based on changes to the Git repository, ensuring consistent and controlled deployments.

- *Collaborative workflow*: Encourage collaboration and code review among team members by utilizing Git's pull request mechanism, ensuring quality and compliance before merging changes into the main branch and enabling communication and feedback loops through code reviews, comments, and discussions.

- *How to start*:

Before diving into the steps, let's briefly understand what GitOps is.
GitOps is a methodology that **uses Git as a single source of truth** for managing infrastructure and application deployments. **It involves storing the desired state** of your infrastructure and applications in Git repositories and using automation to ensure that the actual state matches the desired state.
Also, we need to define what a `Git webhooks` is, `Git webhooks` are defined as a method to deliver notifications to an external web server whenever certain actions occur on a repository.
For example, when a repository is updated, this could trigger an event that could trigger CI builds, deploy an environment, or in our case, modify the configuration of our infrastructure.
A webhook can execute specified commands between apps over the web. The automation controller provides webhook integration with GitHub and GitLab, but for this example, we will be integrating with GitHub.

== Create a GitHub Personal Access Token (PAT)

The GitHub personal access token (PAT) is one of the credentials to associate the Ansible workflow with your Git repository.

Generate a personal access token (PAT) with the automation controller.

1. In the profile settings of your GitHub account, click `Settings.`
2. Below the Personal settings, click `Developer Settings.`
+
image::https://github.com/redhat-adoption-practice/wiki/blob/main/images/gitops-github-dev-settings.png["GitHub - Developer Settings"]

3. In the Developer settings, click `Personal access tokens.`
4. From the Personal access tokens screen, select `Tokens (Classic)` (For this example), then click the `Generate new token` button.
5. When prompted, enter your GitHub account password to continue.
6. In the `Note` field, enter a brief description of what this PAT will be used for.
7. In the `Expiration` drop-down, select `No expiration`; for this example, this is not recommended for production environments.
8. Except for invites, The automation controller webhook only needs repo scope access in the' Scope' fields. For information about other scopes, click the link above the table to access the docs.
+
image::https://github.com/redhat-adoption-practice/wiki/blob/main/images/gitops-github-pat.png["GitHub - PAT",500,500,align="center"]
9. Click the Generate Token button at the bottom of the page.

Once our PAT is in place, the next step is to create a Git repository triggered by our GitHub webhooks when changes are made.

== Review the Demo Repository

Let's use the following playbook as an example:

.container-playbook.yml playbook
[source,yaml]
----
---
- name: Configure a Color Application
  hosts: appservers
  become: true
  tasks:
    - name: Create a Color Container
      containers.podman.podman_container:
        name: colors
        image: docker.io/mmumshad/simple-webapp-color:latest
        state: started
        network: host
        ports:
          - "{{ host_port }}:{{ container_port }}"
        env:
          APP_COLOR: "{{ color }}"
          tree: "{{ tree }}"
----

The `group_vars/all.yml` is where we will modify the container that will trigger changes in the repository.

For this example, the `group_vars/all.yml` file looks like this.

.group_vars/all.yml vars file
[source,yaml]
----
color: "BLUE"
tree: "trunk"
host_port: 8080
container_port: 8080
----

Also, for this example, we have the `requirements.yml` file that ensures we have the `containers.podman` collection available to use within the execution environment to run the playbook.

.requirements.yml file
[source,yaml]
----
---
collections:
- name: containers.podman
----

== Creating Ansible Automation Platform Resources

Within the Automation controller dashboard, we must first create the **credential resources** to ensure that the new project, workflow, and job template can easily attach the previously created `Demo PAT` credential.

Within the Automation controller dashboard:

. Under **Resources → Credentials**, click the blue **Add** button.
  .. Provide a **Name**, e.g. `Demo PAT`.
  .. Select **GitHub Personal Access Token** as the **Credential Type**.
  .. Within **Type Details**, add the secret using the previously generated token from GitHub.
. Click **Save**.

Once the **Demo PAT** credential is in place, we must create an additional credential to access the host running the nginx webserver. In this example, this is an AWS instance.

To access this host, I will create a new credential that stores the AWS credentials.

. Under **Resources → Credentials**, click the blue **Add** button.
  .. Provide a **Name**, e.g. `AWS Credentials`.
  .. Select **Machine** as the **Credential Type**.
  .. Within **Type Details**, add the **SSH Private Key** in the text area.
. Click **Save**.

Once both credentials are in place, We need to create an inventory that stores the details of the AWS instance.

I will create an inventory file to add details of my AWS instance.

. Under **Resources → Inventories**, click the blue **Add → Add inventory** button.
  .. Provide a **Name**, e.g. `Demo Inventory`.
. Click **Save**.
. Under **Resources → Inventories**, click **Demo Inventory**.
. Click the tab labeled **Hosts** and the **Add** button.
  .. Provide a **Name**, e.g. `Demo Host.`

.AWS dynamic inventory using the ARN of the IAM role
[source,yaml]
----
---
ansible_host:
ansible_user: ec2-user
----

With the credentials and inventory resources set, we will create a `Demo project.` **This project aims to create a workflow containing a job template that automatically runs every time an update to the `App Demo` repository occurs**.
This strategy ensures that as we change the `App Demo` settings within the Git repository, the `site.yml` playbook runs to make the appropriate changes.

Within the automation controller dashboard:

. Under **Resources → Projects**, click the blue **Add** button.
. Provide a **Project Name**, e.g., `Demo Project.`
. Select **Default** as the Organization.
. Select **Default execution environment** as the **Execution Environment**.
. Select **Git** as the **Source Control Credential Type**.
. Within **Type Details**, add the **Source Control URL (the GitHub repository)**.
. Within **Options**, select **Clean, Delete, Update Revision on Launch**.
. Click Save.

Next, create a workflow template.

. Under **Resources → Templates**, click the blue **Add → Add workflow template**.
. Provide a **Workflow Name**, e.g., `Demo Workflow.`
. Within **Options**, checkmark **Enable Webhook**.
  .. Within **Webhook details**, select **GitHub** as the **Webhook Service**.
  .. Within **Webhook details**, select your **GitHub PAT** token previously created as the **Webhook Credential**, e.g. `Demo PAT`.
. Click **Save**.
. Within the **Please click the Start button to begin** window, click the **Save** at the top right corner.
. Copy the **Webhook URL** and the **Webhook Key** as they will be used later.

== Enabling GitHub Webhooks for the Demo Repository

With the Ansible Automation Platform workflow template created and the GitHub repository with the required files in place, the next step is to enable webhooks for our repository, e.g., `demo_wh.`

. Select the **Settings** tab at your GitHub repository's homepage.
. Within the **Settings** tab, select **Webhooks**.
+
image::https://github.com/redhat-adoption-practice/wiki/blob/main/images/gitops-github-webhook-1.png["GitHub - Webhook",500,500,align="center"]
. Within the **Webhooks** section, select the **Add webhook** button.
. Enter the **Payload URL** (Webhook URL of the workflow that you copied previously).
. Change the **Content type** drop-down to **application/json**.
. Enter the **Secret** (Webhook key of the workflow you copied previously).
. Leave the defaults to push events, and click the button **Add webhook**.
+
image::https://github.com/redhat-adoption-practice/wiki/blob/main/images/gitops-github-webhook-2.png["GitHub - Webhook",500,500,align="center"]

[WARNING]
====
By default, GitHub verifies SSL certificates when delivering payloads. If your automation controller SSL certificates are not signed, please disableSSL verification.
====

=== Creating the Demo Job Template

The `Demo job template` runs the `container-playbook.yml` file automatically every time an update to the Git repository occurs.

To create the job template within your automation controller dashboard:

. Under **Resources → Templates**, click the blue **Add → Add job template**.
. Provide a **Template Name**, e.g., `Demo Job.`
. Select **Run** as the **Job Type**.
. Select **Demo Inventory** as the **Inventory**.
. Select **Demo Project** as the **Project**.
. Select **Default execution environment** as the **Execution Environment**.
. Select **container-playbook.yml** as the **Playbook**.
. Select **Credentials** and select **AWS Credentials**.
. Within **Options**, select **Enable webhook**.
. Select **GitHub** as the **Webhook Service**.
. Select your **GitHub PAT token** previously created as the **Webhook Credential**, e.g., `Demo PAT.`
. Click Save.

== Updating the Demo Workflow

Previously, the **Demo workflow** was created. This workflow ensures that the **Demo Project** is always in sync and that the **Demo Job** runs the `container-playbook.yml` whenever changes are made to the **Demo repository**.

. Under **Resources → Templates**, select your **template**. e.g., `Demo Workflow.`
. Within the **Details section**, select the **Visualizer tab** and click the green **Start**.
. For **Node Type**, select **Project Sync** and select the appropriate project, e.g., `Demo Project,` and click **Save**.
. Hover over the **Demo Project** and select the **plus "+" symbol**.
. Within the **Add Node** window, select **On Success** when this node should be executed and click **Next**.
. Select the **Demo Job** as the **Node Type** and click **Save**.
. Once brought back to the **Visualizer**, select the **Save** button at the top right corner.

== Verify the GitOps Demo Setup

To test if all works correctly, head to one of the `appserver` hosts running the container. Once there, run the command `podman ps`:

.Verify initial podman images in the appserver host
[source,shell]
----
$ ssh -i </path/to/aws-private-key.pem> ec2-user@<APPSERVER01 IP>
$ sudo podman ps
CONTAINER ID  IMAGE  COMMAND     CREATED   STATUS    PORTS      NAMES
----

[NOTE]
====
The first time you run `podman ps`, you should have no containers running as you haven't run the `Demo workflow.`
====

Head over to the **Demo GitHub** repository and modify the **demo/group_vars/all.yml** file where you change the variable from `color: "BLUE"` to `color: "YELLOW"` and git push the changes.

You can head to your automation controller dashboard to see the **Demo workflow** running. Once complete, within your `appserver,` verify that the container has the changes made:

.Verify `APP_COLOR=YELLOW` environment variable is set on the `colors` container
[source,shell]
----
$ ssh -i </path/to/aws-private-key.pem> ec2-user@<APPSERVER01 IP>
$ podman exec -it colors env

PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
TERM=xterm
container=podman
PYTHON_VERSION=3.7.0
PYTHON_PIP_VERSION=18.0
LANG=C.UTF-8
GPG_KEY=0D96DF4D4110E5C43FBFB17A2A347FA6AA65421D
APP_COLOR=YELLOW
tree=trunk
HOME=/root
----

[NOTE]
====
Notice how the container is now running and has the color YELLOW.
====

Returning to the **Demo GitHub** repository and modify the **demo/group_vars/all.yml** again, changing the color from `YELLOW` to `GREEN` and git push your changes.

The automation controller dashboard will run the **Demo workflow**, and once completed, let's re-run the same exec command from the `appserver host` and see that the color has now changed to `GREEN.`

.Verify `APP_COLOR=GREEN` environment variable is set on the `colors` container
[source,shell]
----
$ ssh -i </path/to/aws-private-key.pem> ec2-user@<APPSERVER01 IP>
$ podman exec -it colors env

PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
TERM=xterm
container=podman
PYTHON_VERSION=3.7.0
PYTHON_PIP_VERSION=18.0
LANG=C.UTF-8
GPG_KEY=0D96DF4D4110E5C43FBFB17A2A347FA6AA65421D
APP_COLOR=GREEN
tree=trunk
HOME=/root
----

This exercise aimed to show the power of Ansible and GitOps.

While this example is a simplistic color value change of the application, imagine if we applied this for:

- Patching the infrastructure or application because of a security threat.
- Updating the application to a newer version.

And the inherited benefits:

- Standardize configurations of infrastructure and applications.
- Inherit the benefits of version control of the configurations.
- Easily track changes in the configuration settings, making fixing issues easier.
- Have one source of truth for our infrastructure and applications.