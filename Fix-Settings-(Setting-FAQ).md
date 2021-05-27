## Setting FAQ

**Question:** I have a problem connecting to docker such as `docker: Got permission denied while trying to connect to the Docker daemon socket`

**Answer:** If denied permission to connect to Docker daemon socket, run:
```bash
$ sudo chmod 666 /var/run/docker.sock
```

##
**Q:** What if `make check` fails on wsl?

**A:** set the `$PATH`
```bash
$ PATH=$(/usr/bin/printenv PATH | /usr/bin/perl -ne 'print join(":", grep { !/\/mnt\/[a-z]/ } split(/:/));')
```