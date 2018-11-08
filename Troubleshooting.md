# Troubleshooting

1) [Installation Issues](troubleshooting-installation)
2) [Runtime Issues](troubleshooting-runtime)

## Unexpected Errors During Firmware Analysis
This most likley happens if you ran out of memory at some point. Check your swap utilizing `$free`. If there is data in your swap, it is in indicator that the out of memory situation occured. 
**Solution:** Try to reduce the `[Expert-Setting] -> unpack_throttle_limit` option in `src/config/main.cfg`. This might slow down the analysis speed, but reduces the amount of memory used by FACT.

## Docker DNS Issue in Ubuntu 18.04.
At the moment docker cannot handle a local systemd-resolver as present in Ubuntu 18.04. If your machine has no access to the fallback DNS server 8.8.8.8 docker image creation will fail.  
**Solution:** Follow this [guide](https://askubuntu.com/questions/907246/how-to-disable-systemd-resolved-in-ubuntu) to deactivate the local systemd-resolver in ubuntu 18.04.