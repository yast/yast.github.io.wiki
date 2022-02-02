# Tips and Tricks

Here are some Tips and Tricks related to YaST. Currently this is just a place for dumping your ideas and knowledge. We should sort, move, ... etc later when we have enough data.


## Building Packages

### Use RAM disk for package building

To build packages faster you can build them in RAM. The speed up is bigger with rotational disks, on the other hand with SSD you can save quite a lot of writing (less wear off):

```sh
# use bigger size if needed
sudo mount -t tmpfs tmpfs -o size=1G,mode=0777 /var/tmp/build-root/
osc build
sudo umount /var/tmp/build-root/
```

1GB is enough for vast majority of YaST packages but in some cases you might need to use a bigger RAM disk.


### Build an YaST Package Chain from Sources

If you change several YaST packages at once and you need to build the RPMs
with the new packages use `-k` (keep) and `-p` (prefer) `osc` options for each package:

```
rake osc:build["-k /tmp/new_packages -p /tmp/new_packages"]
```

You need to build the packages in the correct build dependency.

### Using a Different Build Target

```
YAST_SUBMIT=sle12sp1 rake osc:build
```

See the [targets.yml](https://github.com/yast/yast-rake/blob/master/data/targets.yml) for the complete list of the supported targets.


### Build a DUD (Driver Update Disk)
```
mkdud --create dud.cpio.gz --dist sle12 my_updated_package.rpm
```

To include a new `control.xml` put it into `inst-sys` directory and then use
```
mkdud --create dud.cpio.gz --dist sle12 my_updated_package.rpm inst-sys
```

## Expand RPM Macros in a Spec File

Expanding the RPM `%macros` in a specfile:

```shell
rpmspec --parse *.spec
```

# Code

## Conflicting Class Names

Unfortunately there are some YaST class names which conflict with the native Ruby classes.
If you need to use the Ruby classes you usually need to fully qualify the name with a double colon, e.g. `::String`.

Be careful when referring to these classes:

- `String`
- `FileUtils`
- ???

# YaST at Installation

- [Installer self-update](https://github.com/yast/yast-installation/blob/master/doc/SELF_UPDATE.md)
- [yupdate - update the installer from GitHub](https://github.com/yast/yast-installation/blob/master/doc/yupdate.md)

# YaST at Run Time

## YaST Installation Theme

Using the YaST installation theme in a running system:

```shell
Y2STYLE=installation.qss yast2 repositories
```

# Registration

- [Using SMT or other registration server](https://github.com/yast/yast-registration/wiki/Changing-the-Registration-Server)
- [AutoYaST extension identifiers for SLES](https://github.com/yast/yast-registration/wiki/Available-SCC-Extensions-for-Use-in-Autoyast)
- [Loading registration codes from an USB flash disc](https://github.com/yast/yast-registration/wiki/Loading-Registration-Codes-From-an-USB-Storage-(Flash-Drive-HDD))
- [OpenSSL certificates](https://github.com/yast/yast-registration/wiki/OpenSSL-Certificates)
- [Testing registration codes](https://github.com/yast/yast-registration/wiki/Testing-Registration-Codes)

See more at [Registration Wiki](https://github.com/yast/yast-registration/wiki)

# Migration

- [How to Debug Migration Problems](https://github.com/yast/yast-migration/wiki/Debugging)

# AutoYaST

- [Example AutoYaST Profiles](https://autoyast.github.io/)

# Package Management

- [Example Code for initializing libzypp from YaST](https://github.com/yast/yast-pkg-bindings/wiki/Code-Snippets)

# Virtualization

## VirtualBox Remote Display

- Install the [VirtualBox Extension Pack](https://www.virtualbox.org/wiki/Downloadshttps://www.virtualbox.org/wiki/Downloads)
- Enable remote access in the VM setup (Display➔Remote Display➔Enable Server)
- Make sure `krdc` package is installed
- Connect to the VM using command `krdc rdp://localhost:3389`

## Emulating a Serial Console in VirtualBox

- Install the `socat` utility (`zypper in socat`) in the host system
- Create a new virtual machine in VirtualBox, configure it for installing the requested
  product (i.e. add the selected ISO image as a virtual CD drive)
- In "Settings" -> "Serial Ports" set "Enable Serial Port", "Port Number": COM1,
  "Port Mode": "Host Pipe" Select "Create Pipe" checkbox, enter path to the created pipe file in
  "Port/File Path" (e.g. `/home/user/com1`)
- Boot the machine
- In the host run command `socat unix-connect:/home/user/com1 stdio,raw,echo=0,icanon=0`
  in a terminal (replace `/home/user` by the path set in the serial port config)
- In the VM boot prompt add `console=ttyS0,115200` option (or you can enter that using the text menu in the serial console)
- Start the installation
- You should see the boot process and then textmode YaST installer in the serial console terminal. Install the system as usually, there is nothing specific to serial console installation (besides it is in textmode).

# Testing

## Simple Web Server

If you need to quickly run a web server to serve a testing AutoYaST profile or installation repository at [http://localhost:8000/](http://localhost:8000/)

```shell
ruby -run -ehttpd . -p8000
```

To use HTTPS ([https://localhost:8000/](https://localhost:8000/)) run

```shell
# generate a random SSL certificate at every start
ruby -r webrick/https -e 'WEBrick::HTTPServer.new(Port: 8000, DocumentRoot: ".", SSLEnable: true, SSLCertName: [["CN", "localhost", OpenSSL::ASN1::PRINTABLESTRING]]).start'
# use a custom certificate and key
ruby -r webrick/https -e 'WEBrick::HTTPServer.new(Port: 8000, DocumentRoot: ".", SSLEnable: true, SSLCertificate: OpenSSL::X509::Certificate.new(File.read("cert.pem")), SSLPrivateKey: OpenSSL::PKey::RSA.new(File.read("key.pem"))).start'
```

## RPM Repository

- [Signed empty RPM repository](https://github.com/lslezak/empty_repo) suitable for testing in YaST

# Miscellaneous

## Timestamping STDOUT

Print time stamp for each STDOUT line to see how long does it take to print some line from program start or since printing the previous line.

Install the `moreutils` package(`zypper in moreutils`).

```shell
# time from start
<command> | ts -s %.s
# time for each line
<command> | ts -i %.s
# if the <command> uses STDOUT buffering you might disable
# that with some command line option or you might try the `unbuffer` tool
unbuffer <command> | ts -s %.s
```

Example to find long running unit tests:

```shell
rake test:unit | ts -i %.s
```

## Debugging SSL Problems

- [SSL Debugging Hints](https://github.com/yast/yast-registration/wiki/OpenSSL-Debugging-Hints)

## Screen Recording

See these blog posts:

- http://blog.ladslezak.cz/2016/01/18/recording-screencast-in-linux/
- http://blog.ladslezak.cz/2016/09/08/editing-screencast/

## Attaching a Screenshot at GitHub

You can attach images and screenshots to GitHub README and Wiki. The problem
is where to store the images. You can store them directly [in the Git repository](
https://help.github.com/articles/adding-images-to-wikis/), but the problem is
that these images will be included in every clone and the Git repository size
can grow up pretty quickly.

The solution is to attach the assets into a GitHub issue and link them from
elsewhere. See [this article for the details](
http://solutionoptimist.com/2013/12/28/awesome-github-tricks/).

## Useful Links

- [New kbd Package vs. kbd-legacy](https://gist.github.com/shundhammer/099aee2c84c24bb155805cd7ef23c515)
- [GitHub keyboard shortcuts](https://docs.github.com/en/get-started/using-github/keyboard-shortcuts)
- [NCurses debugging script](https://bugzilla.suse.com/show_bug.cgi?id=1195046#c9)
- [Libzypp solver flags in `y2log`](https://github.com/openSUSE/libzypp/wiki/The-Solver-Status-Flags)

## Quick Docker Crash Course

### Terminology

- **image** - root filesystem with some additional attributes
 (e.g. the default environment variables), changes done by a container are local
- **container** - running instance using a Docker image, each instance has
  its own writable overlay so they cannot change the original image or affect
  the other containers using the same image
- **volume** - special directory in the container tree which is mapped to a host
  directory (outside the Docker image), can be used for persistent data or for
  sharing data between several containers

See more in the [Docker Glossary](https://docs.docker.com/glossary/).

### Links

- [Docker Home Page](https://www.docker.com/)
- [Dockerfile reference](https://docs.docker.com/engine/reference/builder/)
- [Docker Run reference](https://docs.docker.com/engine/reference/run/)
- [Docker Hub](https://hub.docker.com/) - the default image repository

### Installation

- Install Docker: `sudo zypper in docker`
- Start the Docker service `sudo systemctl start docker`
- Start it at boot `sudo systemctl enable docker`
- Add yourselves into the `docker` user groups otherwise you will need to run all 
  commands below as the `root` user: `` sudo usermod -a -G docker `whoami` ``

### Basic Docker Commands

- `docker build -t <tag> . ` build an image from `Dockerfile`,
  the last argument is a directory with `Dockerfile`. The build steps are cached,
  repeated builds use the previous results if possible.
- `docker images` prints the locally available images (built or downloaded)
- `docker pull` downlod an image from a server
- `docker run -it --rm <image> <command>` start a new container
  (`-i` interactive, `-t` use a TTY, `--rm` remove the container after exiting,
  see the [Docker Run reference](https://docs.docker.com/engine/reference/run/))
- `docker ps` prints containers (`-a` also stopped)

### Examples

- `docker run -it -p 8080:80 nginx` download and run the nginx container
  (to check open [http://localhost:8080](http://localhost:8080))
- `docker run -it -p 3306:3306 -e MYSQL_ROOT_PASSWORD=123 mysql` start an MySQL
  server, connect with `mysql -h 127.0.0.1 -u root -p` shutdown using 
  the `mysqladmin -h 127.0.0.1 -u root -p shutdown` command

### Tips & Tricks

- `CTRL-p` `CTRL-q` detach from terminal (in TTY mode)
- `docker attach <container>` attach back
- `docker top <container>`
- `docker stats <container>`
- `docker commit` save result of a stopped container, make the changes permanent

### Cleanup

- `docker rm <container>` remove a container
- `docker rmi <image>` remove an image
- `docker images -q --filter "dangling=true" | xargs docker rmi` remove unused images

### Big Cleanup

Be careful when running these:

- `` docker rm `docker ps -a -q` `` removes **all** containers
- `` docker rm `docker ps -f "status=exited" -q` `` removes **all exited** containers
- `` docker rmi `docker images -q` `` removes **all** images
