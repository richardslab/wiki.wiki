We recommend using Globus for fast file transfer to and from Compute Canada.
For using Globus, refer to Compute Canada’s wiki (https://docs.computecanada.ca/wiki/Globus) and Globus docs (https://docs.globus.org/how-to/globus-connect-personal-linux/).

If you would like to transfer files from HYDRA to Compute Canada (or vice versa), here are some notes.

#1. You also have to install the tool called “Globus Connect Personal” in your directory (or scratch directory) on HYDRA. To download the tool, go to https://app.globus.org/file-manager/gcp and choose “Globus Connect Personal for Linux ” (or you can wget https://downloads.globus.org/globus-connect-personal/v3/linux/stable/globusconnectpersonal-latest.tgz
).

#2. Once you downloaded the tool, run
```
tar -zxvf globusconnectpersonal-latest.tgz 
cd globusconnectpersonal-*/
./globusconnectpersonal -setup
```
This will give you a URL with which you can obtain your unique connection key for Globus. Copy and paste the key to globusconnectpersonal following the setup instruction. During this setup, you can choose the name for this access point (e.g., hydra).
Note: this setup process needs to be done only once.

#3. To initiate the connection, type
```
./globusconnectpersonal -start 
```
Keep it running to maintain the connection (We recommend you use tmux for this purpose).
However, this will allow you to access files ONLY under your home directory.
If you want to access your files under the scratch directory, you have to point Globus to the scratch as follows.
```
./globusconnectpersonal -start -restrict-paths /scratch/richards/
```
#4. Go to file manager at Globus Compute Canada (https://globus.computecanada.ca/file-manager).
Select Two access points (called “ENDPOINTs” on Globus). One is HYDRA and the other is your current login node of Compute Canada (e.g., For Graham, it’s “computecanada#graham-globus”).
And you are ready to transfer files!

![](https://github.com/richardslab/wiki/blob/main/Globus_file_transfer.png)