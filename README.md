# Docker-bases images for iMio

This repo is used to create base images for iMio organization.

The name of image is `common/base` and we use different tag.

We use Ubuntu because of this package https://packages.ubuntu.com/xenial/libreoffice-script-provider-python.
It offers a much simpler way to install everything documentgenerator related.

Ubuntu is closer to the dev environment.

## Tags

- [`py2-ubuntu-22.04`, (*py2/ubuntu/22.04/Dockerfile*)](https://github.com/imio/docker-bases/blob/master/py2/ubuntu/22.04/Dockerfile)
- [`py3-ubuntu-20.04`, (*py3/ubuntu/20.04/Dockerfile*)](https://github.com/imio/docker-bases/blob/master/py3/ubuntu/20.04/Dockerfile)
- [`py3-ubuntu-22.04`, (*py3/ubuntu/22.04/Dockerfile*)](https://github.com/imio/docker-bases/blob/master/py3/ubuntu/22.04/Dockerfile)
- [`py3-ubuntu-24.04`, (*py3/ubuntu/24.04/Dockerfile*)](https://github.com/imio/docker-bases/blob/master/py3/ubuntu/24.04/Dockerfile)
- [`py3-ubuntu-26.04`, (*py3/ubuntu/26.04/Dockerfile*)](https://github.com/imio/docker-bases/blob/master/py3/ubuntu/26.04/Dockerfile)
- [`py3-ubuntu-26.04-uv`, (*py3/ubuntu/26.04-uv/Dockerfile*)](https://github.com/imio/docker-bases/blob/master/py3/ubuntu/26.04-uv/Dockerfile)

## Images
In this section, we explain what is on your base images

### Timezone
We add "Europe/Brussels" timezone

### Base user
We use same user in all our applications

| key      | value |
|----------|-------|
| username | imio  |
| uid      | 913   |
| gid      | 209   |


### Tools lib
We preinstall some tools on image
- curl
- htop
- bash-completion
- htop
- iproute2
- tzdata
- vim

### uv variant
Tags ending with `-uv` are the matching base image plus [uv](https://docs.astral.sh/uv/) (`uv` and `uvx` in `/usr/local/bin`).

## Tests
Into a folder (example py3/ubuntu/24.04/) we add a docker-compose.test.yml file used to run tests.
```
    $ cd py3/ubuntu/24.04/
    $ docker-compose -f docker-compose.test.yml run sut
```

# License

The project is licensed under the MIT.
