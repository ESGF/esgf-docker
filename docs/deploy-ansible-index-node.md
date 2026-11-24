# Deploy an ESGF Index Node using Ansible

This guide covers the Ansible `index` role in `esgf-docker`. It deploys the
index-node components selected by the configuration, including Solr and the
`esg-search` application by default. For data serving, see the
[ESGF Data Node Ansible deployment guide](./deploy-ansible-data-node.md).

The playbook and associated roles are in [deploy/ansible/](../deploy/ansible/).
See the [index role defaults](../deploy/ansible/roles/index/defaults/main.yml)
for all available variables.

## Running the playbook

Before deploying, install [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html),
ensure you have root access on the target host, and check that it has at least
4 GB of free disk space.

Create a configuration directory outside the `esgf-docker` repository. Store
secrets using a tool such as [Ansible Vault](https://docs.ansible.com/ansible/latest/user_guide/vault.html).
In that directory, create an inventory containing the index host:

```ini
# /my/esgf/config/inventory.ini

[index]
esgf-index.example.org
```

Set variables in `/my/esgf/config/group_vars/index.yml` or
`/my/esgf/config/host_vars/esgf-index.example.org.yml`. Then run the playbook
from the `esgf-docker` repository:

```sh
ansible-playbook -i /my/esgf/config/inventory.ini ./deploy/ansible/playbook.yml
```

For a combined data and index node, put the host in both `[data]` and
`[index]` and follow the [Data Node guide](./deploy-ansible-data-node.md) for
data-specific configuration.

## Configuring the index node

### Setting the image version

By default, the playbook uses the `latest` image tag. For production
installations, use an immutable tag, such as a release tag or commit hash
(see [Image tags](../README.md#image-tags)).

Set the tag and pull behavior in `/my/esgf/config/group_vars/all.yml`:

```yaml
image_tag: a031a2ca
image_pull: false
```

To use a custom image registry, set `image_prefix`, for example:

```yaml
image_prefix: registry.example.com/esgf
```

### Setting the web address

By default, the web address is the target host's FQDN. Set `hostname` in the
inventory if the service uses a different public name:

```ini
[index]
esgf-index01.example.org hostname=esgf-index.example.org
```

### Enabling and disabling components

Index components are enabled by default. Control them with these variables
in the index group or host variables:

```yaml
solr_enabled: true
search_enabled: true
```

### Configuring Solr replicas

The playbook configures local Solr master and slave instances, with the
`esg-search` application querying the slave. To include indexes from other
sites, configure `solr_replicas`. The playbook creates a local replica for
each listed remote index:

```yaml
solr_replicas:
  - name: ceda-index-3
    master_url: https://esgf-index3.ceda.ac.uk/solr
  - name: llnl
    master_url: https://esgf-node.llnl.gov/solr
```

Each entry requires a unique `name` and a `master_url`. An optional
`poll_interval` overrides the replica polling interval. See the
[index role defaults](../deploy/ansible/roles/index/defaults/main.yml) for
additional options.

### Using external Solr instances

To use external Solr instances instead of deploying local ones, disable local
Solr and configure the external URLs:

```yaml
solr_enabled: false
solr_master_external_url: http://external.solr:8984/solr
solr_slave_external_url: http://external.solr:8983/solr
```

You can still configure `solr_replicas`. When local Solr is disabled, search
uses the `master_url` for each listed replica directly. If an external Solr
host uses the `esgf-ansible` configuration, its firewall may need to expose
port `8984` for the master.

## Testing the search endpoint

After deployment, the following endpoint should return a JSON response:

```text
http://<index-hostname>/esg-search/search?fields=*&type=File&latest=true&format=application%2Fsolr%2Bjson&limit=10&offset=0
```

## TLS and access control

TLS and access-control settings are shared with the data-node deployment.
See [Enabling SSL](./deploy-ansible-data-node.md#enabling-ssl) and
[Enabling access control](./deploy-ansible-data-node.md#enabling-access-control)
in the Data Node guide. Apply the settings to the index host or index group
as appropriate.
