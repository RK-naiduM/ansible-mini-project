# Ansible Mini Project

This is a small hands-on Ansible project I built to learn automation.  
It does the following on localhost (WSL2/Ubuntu):

- Installs Nginx
- Deploys a simple HTML page
- Starts and enables Nginx

## How to run

```bash
ansible-playbook -i inventory.ini deploy_web.yml --ask-become-pass
