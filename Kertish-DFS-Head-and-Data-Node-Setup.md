1. On each machine, do the following:
  - `apt-get install zip unzip`: this will allow you to interact with ZIP files.
  - `wget https://github.com/freakmaxi/kertish-dfs/releases/download/v21.2.0066/linux_v21.2.0066_amd64.zip`: this will download the latest build of Kertish-DFS for linux (amd64). 
  - `unzip linux_v21.2.0066_amd64.zip`: this will unzip the newly downloaded file/.

***

2. For the head machine:
  - Copy the Kertish-head executable from the unzipped file to `/usr/local/bin` folder on the system.
  - Give execution permission to the file `sudo chmod +x /usr/local/bin/kertish-head`
  - Create an empty file in your user path, copy-paste the following and save the file:
> #!/bin/sh
> 
> export MANAGER_ADDRESS="http://127.0.0.1:9400" # Modify the values according to your setup
>
> export MONGO_CONN="mongodb://root:pass@127.0.0.1:27017" # Modify the values according to your setup
>
> export LOCKING_CENTER="127.0.0.1:22119" # Modify the values according to your setup
>
> /usr/local/bin/kertish-head
  - Give execution permission to the file `sudo chmod +x [Saved File Location]`
  - Execute the saved file: `sudo ./FileName`

***

3. For the Data machine:
  - Copy `kertish-data` executable to `/usr/local/bin folder` on the system.
  - Give execution permission to the file `sudo chmod +x /usr/local/bin/kertish-data`
  - Create following folders - /opt/c1n1 - /opt/c1n2 - /opt/c2n1 - /opt/c2n2
  - Create an empty file on your user path named `dn-c1n1.sh`, copy-paste the following and save the file:
  > #!/bin/sh
  >
  > export MANAGER_ADDRESS="http://127.0.0.1:9400" # Modify the values according to your setup
  >
  > export SIZE="1073741824" # 1gb
  >
  > export ROOT_PATH="/opt/c1n1"
  >
  > /usr/local/bin/kertish-data
  - Give execution permission to the file `sudo chmod +x [Saved File Location]`
  - Execute the saved file.
  - Repeat these steps for `dn-c1n2.sh, dn-c2n1.sh, dn-c2n2` making sure to change the ROOT_PATH to the proper folder
 