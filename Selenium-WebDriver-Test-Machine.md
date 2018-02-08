## VMware Workstation or VMware Fusion
- Create minimal virtual machine from Windows 10 ISO
- Install VMware tools
## Windows Installation
- Install Windows 10 and apply all updates.
- Turn on Developer mode from System Settings and reboot.
## Enable Windows Subsystem for Linux
- Enable Windows Subsystem for Linux from Control panel and reboot.
- Install Ubuntu from http://aka.ms/wslusers.
- Create Linux user and password
## Updates to Ubuntu
- sudo apt-get update
- sudo apt-get -y install ruby
- gem install bundle
## Terminal Emulator
- https://github.com/mintty/wsltty/releases/download/1.8.3.2/wsltty-1.8.3.2-install.exe
## Take Snapshot
- Take a snapshot from VMware.
### Shapshot Management
- Restore your snapshot periodically.
- Apply operating system updates.
- Take another snapshot.
- Emend your computer again.
## Install [emend](http://GitHub.com/Traap/emend/)
- Create bash shell
```bash
$ cd $HOME \
     && git clone http://github.com/Traap/emend.git \
            && cd emend \
            && bundle install \
            && bundle exec rake \
            && bundle exec rake install
            && emend --verbose
```
## Use emend to finish setting up a Selenium WebDriver Test Machine
- Create bash shell
```bash
cd $HOME
   && git clone http://github.com/Traap/emend-computer.git
   && cd emend-computer
   && emend --verbose --nodryrun --bundle=selenium-webdriver-machine