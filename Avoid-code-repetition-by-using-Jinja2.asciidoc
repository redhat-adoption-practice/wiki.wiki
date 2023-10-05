== Avoid code repetition by using Jinja2

Whenever you find yourself creating multiple similar tasks like: 

[source,yaml]
----
---

- name: Set mem_size fact for 8G
  set_fact:
    mem_size: 8G
  when: ((ansible_memtotal_mb/1024)|int) > 6

- name: Set mem_size fact for 12G
  set_fact:
    mem_size: 12G
  when: ((ansible_memtotal_mb/1024)|int) > 10

- name: Set mem_size fact for 16G
  set_fact:
    mem_size: 16G
  when: ((ansible_memtotal_mb/1024)|int) > 14

----

Use instead :

[source,yaml]
----
    - name: Set mem_size fact
      ansible.builtin.set_fact:
        mem_size: >-
          {{
         '16G' if ansible_memtotal_mb / 1024 | int > 14
         else
            '12G' if ansible_memtotal_mb / 1024 | int > 10
            else
               '6G' if ansible_memtotal_mb / 1024 | int > 6
          }}
----

