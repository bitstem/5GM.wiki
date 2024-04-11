1. Install Ubuntu 22.04.3 LTS (Desktop or Server) on an Intel i5 or i7 NUC (or comparable)

2. Install PPAs and dependencies:
````
sudo add-apt-repository ppa:pistache+team/unstable
sudo add-apt-repository ppa:nuandllc/bladerf
sudo apt-get update
sudo apt-get install bladerf bladerf-fpga-hostedxa4 smcroute
````

3. [Only if using "bladerf" output mode] - Plug your BladeRF into a USB3 port (the blue ones, USB2 will not work) and verify that it's reachable:
````
bladeRF-cli -p
You should get something like this:
  Description:    Nuand bladeRF 2.0
  Backend:        libusb
  Serial:         8bf71f9c103e4eba9a3470517a3aefe8
  USB Bus:        2
  USB Address:    3
````

4. Copy the 5gm_[v.v.v]_amd64.deb package onto the target machine

5. Install it:
````
sudo dpkg -i 5gm_0.5.0_amd64.deb
````
**After executing this command, there will be a warning from dpkg regarding missing packages that you can ignore. The next step will fix this.**

6. Install dependencies:
````
sudo apt-get install -f
````

7. This version installs a systemd unit for 5GM. You can control the service through
````
systemctl start/stop/restart/... 5gm
````

If you want to run the process manually, stop the service first:

````
systemctl stop 5gm
/usr/bin/5gm
````