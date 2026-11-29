For TrueNAS Scale 24.10 Electric Eel and newer

Log in to your TrueNAS Scale box
- go to Apps -> Discover Apps
- in the top right beside Custom App click the 3 dots ... and click Install via YAML
- Name: ps3netsrv (or whatever you want really)
- Custom Config: the contents of docker-compose-truenas.yml modified for your pools and file locations

The server only accepts connections from the IP range at the end of the command, 192.168.1.* by default. Change it to match your own network or your PS3's IP, otherwise the PS3 will be rejected

I am an amateur but I did what I could to make this container set up and boot quickly. The first start after installing or editing the app downloads everything it needs and compiles ps3netsrv from its source, which takes about a minute on my TrueNAS system (a pretty old Dell server) and can take a few minutes if the Ubuntu mirrors are slow. After that, restarts skip the download and come back almost instantly

The volumes section is because I already have my games organized in a folder structure and do not want to have to make copies of them to use with ps3netsrv and I don't want to deal with symlinks
Simply comment out any you are not using, only the base folder is required, and if you are not remapping other folders to it you must create PS3ISO and GAMES folders in it before booting the container
