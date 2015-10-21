Setting up the infrastructure
* assume to set up openstack juno

Upload the releases
* [latest release] (https://github.com/concourse/concourse/releases/latest)
* `$ bosh upload stemcell https://bosh.io/d/stemcells/bosh-aws-xen-hvm-ubuntu-trusty-go_agent`
* `$ bosh upload release https://github.com/concourse/concourse/releases/download/v0.65.1/concourse-0.65.1.tgz`
* `$ bosh upload release https://github.com/concourse/concourse/releases/download/v0.65.1/garden-linux-0.307.0.tgz`

Configure & Deploy
* configure manifest : 
[Guide](http://concourse.ci/deploying-concourse.html#bosh-properties) 
[bosh-lite](https://github.com/concourse/concourse/blob/master/manifests/bosh-lite.yml)
[openstack](https://github.com/GunSik2/cd/wiki/concourse-openstack.yml) 
* `$ bosh deployment path/to/manifest.yml`
* `$ bosh deploy`

Test
* [Tutorial](https://github.com/starkandwayne/concourse-tutorial)
* 
