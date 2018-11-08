# Troubleshooting: Installation

## Docker DNS Issue in Ubuntu 18.04.
At the moment docker cannot handle a local systemd-resolver as present in Ubuntu 18.04. If your machine has no access to the fallback DNS server 8.8.8.8 docker image creation will fail.  
**Solution:** Follow this [guide](https://askubuntu.com/questions/907246/how-to-disable-systemd-resolved-in-ubuntu) to deactivate the local systemd-resolver in ubuntu 18.04.