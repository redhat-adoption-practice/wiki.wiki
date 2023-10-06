In `infrastructure.yml,` we import a playbook that defines the tasks for our entire infrastructure.

.infrastructure.yml playbook
[source,yaml]
----
---
# file: infrastructure.yml
- name: Configure Infrastructure

- import_playbook: webservers.yml
- import_playbook: firewalls.yml
- import_playbook: appservers.yml
----

In a file like `webservers.yml` (also at the top level), we map the configuration of the `webservers` group to the roles performed by the `webservers` group:

.webservers.yml playbook
[source,yaml]
----
---
# file: webservers.yml
- hosts: webservers
  roles:
    - common
    - webtier
----

The idea here is that we can configure our whole infrastructure by running the `infrastructure.yml` playbook, or we could just run a subset by running `webservers.yml.` This is analogous to the "-limit" parameter to ansible but a little more explicit:

.Different ways to run the same tasks
[source,shell]
----
$ ansible-playbook infrastructure.yml --limit webservers
$ ansible-playbook webservers.yml
----
