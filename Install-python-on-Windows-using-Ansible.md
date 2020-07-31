# On Windows machine - 

## Setup Chocolatey Package Manager - 
* https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-windows-10

# On Ansible Control Machine (Centos)

### Create below playbook
`
---
- hosts: windows
  tasks:
    - 
      name: Install python using Chocolatey
      script: installpython.ps1 universe
      register: out

    - debug: var=out.stdout_lines
`