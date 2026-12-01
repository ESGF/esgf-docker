# Deploy ESGF using Ansible

This repository provides an [Ansible playbook](../deploy/ansible/playbook.yml)
for deploying ESGF services using Docker containers.

Choose the appropriate deployment guide:

- [Deploy an ESGF Data Node using Ansible](./deploy-ansible-data-node.md)
- [Deploy an ESGF Index Node using Ansible](./deploy-ansible-index-node.md)
  (documentation under development)

The playbook and associated roles are in [deploy/ansible/](../deploy/ansible/).

**Note:** The existing [Vagrantfile](../Vagrantfile) uses an outdated
CentOS 7 configuration combining Data Node and legacy Index Node services,
including Solr. This example is not validated for ESGF-NG deployments.
