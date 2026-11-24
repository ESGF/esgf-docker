# Deploy ESGF using Ansible

The `esgf-docker` Ansible playbook supports data-node and index-node
deployments. Choose the guide for the role you want to deploy:

- [Deploy an ESGF Data Node using Ansible](./deploy-ansible-data-node.md)
- [Deploy an ESGF Index Node using Ansible](./deploy-ansible-index-node.md)

A host can provide both roles. For a combined deployment, follow both guides
and put the host in both the `[data]` and `[index]` inventory groups.

The playbook and associated roles are in [deploy/ansible/](../deploy/ansible/).

The [Vagrant example](../Vagrantfile) configures both data and index roles, so
it is a combined-node test. It is currently outdated
and may not work.

## Local test installation with Vagrant

This repository includes a [Vagrantfile](./Vagrantfile) that deploys a simple test server using the
Ansible method. This test server is configured to serve data from
[roocs/mini-esgf-data](https://github.com/roocs/mini-esgf-data).

To deploy a test server, first install [VirtualBox](https://www.virtualbox.org/) and
[Vagrant](https://www.vagrantup.com/), then run:

```sh
vagrant up
```

After waiting for the containers to start, the THREDDS interface will be available at http://192.168.100.100.nip.io/thredds.

**NOTE:** The Vagrant installation is known to have problems when run from a Windows host. We do not recommend
installing from Windows.
