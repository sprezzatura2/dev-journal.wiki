* Use `sudo ifconfig docker0` to find the docker ip
* Use the docker ip in configuration files to communicate let docker containers communicate with each other.
* In mkenv, `exec_host` method, add an `else` block with `eval $1`
* In mkenv, `put_host` method, ad an `else` block
