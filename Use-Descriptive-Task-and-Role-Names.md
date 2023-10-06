Use clear and descriptive names to make your playbook tasks and roles easily understandable, improving readability and helping others understand the purpose of each task or role.

.apache.yml playbook
[source,yaml]
----
---
- name: Install Apache Web Server
  hosts: webservers
  tasks:
  - name: Install Apache
    ansible.builtin.yum:
      name: httpd
      state: present
----