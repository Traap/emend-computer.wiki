1. VMware Workstation or VMware Fusion
- Create minimal virtual machine from Windows 10 ISO
- Install VMware tools
2. Windows Installation
- Install Windows 10 and apply all updates.
- Turn on Developer mode from System Settings and reboot.
3. Enable Windows Subsystem for Linux
- Enable Windows Subsystem for Linux from Control panel and reboot.
- Install Ubuntu from http://aka.ms/wslusers.
- Create Linux user and password
4. Updates to Ubuntu
- sudo apt-get update
- sudo apt-get -y install ruby
- gem install bundle
5. Terminal Emulator
- https://github.com/mintty/wsltty/releases/download/1.8.3.2/wsltty-1.8.3.2-install.exe
6. Take snapshot
- Take a shapshot from VMware.
7. Install [emend](http://GitHub.com/Traap/emend/)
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
8. Use emend to finish setting up a Selenium WebDriver Test Machine
- Create bash shell
```bash
cd $HOME
   && git clone http://github.com/Traap/emend.git
   && cd emend-computer
   && emend --verbose --nodryrun -bundle=w10-selenium-webdriver-machine