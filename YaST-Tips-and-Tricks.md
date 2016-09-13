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

Note: `rake osc:build` uses a directory depending on the build target, e.g. `/var/tmp/build-root-openSUSE_Factory` or `/var/tmp/build-root-SLE-12-SP2-GA`. So adapt the mount command accordingly or use
`rake osc:build["--root=/var/tmp/build-root/"]` command for building.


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

# Code

## Conflicting Class Names

Unfortunately there are some YaST class names which conflict with the native Ruby classes.
If you need to use the Ruby classes you usually need to fully qualify the name with a double colon, e.g. `::String`.

Be careful when referring to these classes:

- `String`
- `FileUtils`
- ???

# YaST at Run Time

## YaST Installation Theme

Using the YaST installation theme in a running system:

```shell
Y2STYLE=installation.qss yast2 repositories
```

# Virtualization

## VirtualBox Remote Display

- Install the [VirtualBox Extension Pack](https://www.virtualbox.org/wiki/Downloadshttps://www.virtualbox.org/wiki/Downloads)
- Enable remote access in the VM setup (Display➔Remote Display➔Enable Server)
- Make sure `krdc` package is installed
- Connect to the VM using command `krdc rdp://localhost:3389`


# Miscellaneous

## Shared VNC Session

For sharing a session (e.g. for a demo or presentation)

```sh
# force always shared, otherwise only one person could connect or "-shared"
# option for vncviewer would be needed
vncserver :1 -AlwaysShared
# use the specified desktop instead of the default
WINDOWMANAGER=icewm vncserver :1 -AlwaysShared
# force the initial screen resolution
WINDOWMANAGER=icewm vncserver :1 -geometry 1024x768 -AlwaysShared
```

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

