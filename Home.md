# Current Status

* Support for multiple HAProxy instances
* Set polling interval
* Reports every stat that is a number
* Reports zero values in case that proxy is down

# Planed ToDos

* Define filter for stats in the cfg file
* Package it to make it installable using pip (maybe host on pypi)
* Bash script to enable it as a service (upstart)
* Update logging from simple 'print' to something more feasible