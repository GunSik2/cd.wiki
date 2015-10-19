Setting up the infrastructure
* assume to set up openstack juno

Upload the releases
* [latest release] (https://github.com/concourse/concourse/releases/latest)
* `$ bosh upload stemcell https://bosh.io/d/stemcells/bosh-aws-xen-hvm-ubuntu-trusty-go_agent`
* `$ bosh upload release https://github.com/concourse/concourse/releases/download/v0.65.1/concourse-0.65.1.tgz`
* `$ bosh upload release https://github.com/concourse/concourse/releases/download/v0.65.1/garden-linux-0.307.0.tgz`

Configure & Deploy
* configure [sample manifest](https://github.com/concourse/concourse/blob/master/manifests/bosh-lite.yml)
* [manifest guide](http://concourse.ci/deploying-concourse.html#bosh-properties) 
* `$ bosh deployment path/to/manifest.yml`
* `$ bosh deploy`
