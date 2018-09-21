/etc/gitlab-runner/config.toml 文件的一些配置参考
```
concurrent = 1
check_interval = 0

[[runners]]
  name = "myrunner"
  url = "http://80.80.80.229:8091/"
  token = "ea7639970d12b0d377803be5a9f563"
  executor = "docker"
  [runners.ssh]
    user = "root"
    password = "root"
    identity_file = "/root/.ssh/deploykey"
  [runners.docker]
    tls_verify = false
    image = "python:alpine"
    privileged = false
    disable_cache = false
    volumes = ["/cache"]
    shm_size = 0
    extra_hosts = ["gitlab.dfc.com:80.80.80.229"]
  [runners.cache]
```