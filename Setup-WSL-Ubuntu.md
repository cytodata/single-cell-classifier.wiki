In case you want to run the project on windows you need to setup wsl first:

**installing ubuntu**
- Open 'microsoft store' and install 'ubuntu 18.04 LTS'
- Read the instruction given with this ubuntu app
- - Go in setting to 'Turn windows features on or off'
- - Check the box before 'windows Subsystem for Linux'
- - Reboot your machine

**connect your code via vscode**
- open vscode
- install extension 'remote wsl'
- In the left bottom a green box appears
- - Click it
- - Hit 'Remote WSL Reopen folder in WSL'
- - If all files have changed according to git discards these. It might change everything from unix to dos. You do NOT want that.

**done**
You now can run Ubuntu within windows. You can use it by opening the ubuntu app (you will get the bash shell) or by using remote wsl with vs-code.
