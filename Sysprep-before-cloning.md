* Offline Snapshot of the Virtual Machine(VM)- The VM was turned off and a snapshot was taken (This saves spaces and also helps in maintaining consistency)
* Turned on the VM- Logged into the machine to install all the updates available.
* After downloading/installing the updates, The machine was restarted.
* Turn off the machine again and remember to take an offline snapshot in case if we want to revert back to the initial state.
* The Sysprep tool is available in **c:\windows\system32\sysprep**
* The way in which we can execute the file via command line is described in steps:
1. Switch to the Start screen and type cmd
1. Now press CTRL+SHIFT+ENTER to launch the process with administrative privileges
1. Change the working directory to System32 by typing in - **cd c:\windows\system32\sysprep**
1. Type ** sysprep.exe /oobe /generalize /shutdown /mode:vm** and press Enter.
1. Ths system now shuts down