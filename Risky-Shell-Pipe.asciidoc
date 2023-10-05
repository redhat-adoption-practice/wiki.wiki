= Risky Shell Pipe

Using the Ansible shell module should be restricted only to special cases when no Ansible module can handle a situation. When using pipes in a shell command, enabling the `pipefail` option is recommended. The return status of a pipeline is the exit status of the command. The `pipefail` option ensures that tasks fail as expected if the first command fails.

.Problematic code
[source,yaml]
----
- name: Get satellite host from subscription-manager
  ansible.builtin.shell: "subscription-manager config | awk '/ hostname =/ { print $NF }'"
  changed_when: false
  register: satellite_host
----

.Correct code
[source,yaml]
----
- name: Get satellite host from subscription-manager
  ansible.builtin.shell: "set -o pipefail && subscription-manager config | awk '/ hostname =/ { print $NF }'"
  changed_when: false
  register: satellite_host
----