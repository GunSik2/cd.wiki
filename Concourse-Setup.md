**Setting up the infrastructure**
* assume openstack is installed

**Upload the releases**
* [latest release] (https://github.com/concourse/concourse/releases/latest)
<pre>
$ bosh upload stemcell https://bosh.io/d/stemcells/bosh-aws-xen-hvm-ubuntu-trusty-go_agent
$ bosh upload release https://github.com/concourse/concourse/releases/download/v0.65.1/concourse-0.65.1.tgz
$ bosh upload release https://github.com/concourse/concourse/releases/download/v0.65.1/garden-linux-0.307.0.tgz
</pre>

**Configure & Deploy**
* manifest guide: 
[Guide](http://concourse.ci/deploying-concourse.html#bosh-properties) 
[Garden-Linux-spec](https://github.com/cloudfoundry-incubator/garden-linux-release/blob/7da51a1f0ade37a2e46d41bf657380a193f11aba/jobs/garden/spec)

* manifest sample : 
[bosh-lite](https://github.com/concourse/concourse/blob/master/manifests/bosh-lite.yml)
[openstack](https://github.com/GunSik2/cd/wiki/concourse-openstack.yml) 
<pre>
$ bosh deployment path/to/manifest.yml
$ bosh deploy
</pre>

**Fly CLI Install**
* [Tutorial](https://github.com/starkandwayne/concourse-tutorial)
* Open web browser and download "fly" : http://address:8080/
<pre>sudo chmod 0755 /usr/local/bin/fly
sudo mv fly /usr/local/bin/
</pre>

**Test**
* Save target
<pre>$ fly save-target tutorial --api http://address:8080
</pre>
* Run task 
```
$ fly -t tutorial execute -c task_hello.yml
$ cat task_hello.yml
---
platform: linux
image: docker:///busybox
run:
  path: echo
  args: [hello world]
```
* Run job
```
$ fly -t tutorial configure -c job_hello.yml --paused=false p_job_hello
$ cat job_hello.yml
----
jobs:
- name: job-hello
  public: true
  plan:
  - task: hello
    config:
      platform: linux
      image: docker:///busybox
      run:
        path: echo
        args: [hello world]
```