# Son-analyze installation

The `son-analyze` installation relies on Ansible & Pip.

* First, install the main Ansible playbook:
  * `sudo ansible-playbook install.yml`
* The`pip3` needs to install the dependencies:
  * `pip3 install -rrequirements.txt`
* Finally, `son-analyze` is installed globally on the host with:
  * `python setup.py install`