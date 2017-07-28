**Q: Is Homebrew required to install and run `blitz`?**  
**A:** No, Homebrew is not a requirement, however, it makes installation and use easier. If you do not wish to use Homebrew, you'll need to follow the instructions in the README for manually installing `blitz` and you'll need to make sure `wget` is installed.

**Q: I can use MySQL from the command line but `blitz` fails with the error "MySQL not configured on PATH!". Is this correct?**  
**A:** MySQL is most likely being used as an alias to the MySQL binary from your `~/.bash_profile` or `~/.bashrc`. Check to ensure that the alias is removed, MySQL is configured on the PATH, and proceed to restart your bash session.

**Q: Do I need to install `wget` manually**   
**A:** On a Linux machine, `wget` is usually included in your distro but if not, retrieve it from your package manager of choice. For Mac, If you have Homebrew installed, `blitz` will download and install `wget` if you do not already have it on your environment. If you do not wish to use Homebrew, follow the download and installation steps at the [GNU Wget Project Site](https://www.gnu.org/software/wget/)