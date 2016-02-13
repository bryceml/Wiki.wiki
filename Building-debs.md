
***
# Build Package

Before you can run some of the things you will need to to build a package you will need to set up your defaults with:

`
    $ cat >>~/.bashrc <<EOF
    DEBEMAIL="your.email.address@example.org"
    DEBFULLNAME="Firstname Lastname"
    export DEBEMAIL DEBFULLNAME
    EOF
    $ . ~/.bashrc
`

First download the source tarball and put it in your working folder. Then extract it into a new folder in your working folder. Rename this folder to an official name with correct version number in the format:

android-studio-1.3-2ubuntu1~vivid
                                                  | optional for ubuntu only packages| optional for debian only packages | optional, used if a different version of debs for different distros of the same source tarball track of
                                                  |                                  |                                   |  are used to help keep what is what, kind of like a comment  
where |--packagename--| - |upstream version number| - |     debian deb version       | ubuntu | ubuntu deb version       | ~ | distro |
                                                                         (deb versions count from 1)
       android-studio   -         1.3               -              2                   ubuntu           1                  ~    vivid

for an ubuntu repo I would name it:

android-studio-1.3ubuntu1~vivid

go to the folder you just renamed and run the command

dh_make --native           or         dh_make --indep --native        to automatically choose indep binary in the next step

choose the correct type of package you are making. I find

indep binary

to be the most forgiving.

You must write a changelog in the debian/changelog file. Do this in the folder of your extracted source material using:

 
dch -i --Dist=vivid -u low                  |  dch -a --Dist=vivid -u low
                                            |
for another release of the same source      |  for an initial release

It should look something like:

apache-directory-studio (2.0.0ubuntu1~vivid) vivid; urgency=low

  * Repackaging for ubuntu vivid. 

 -- Author name <author@example.com>  Tue, 04 Aug 2015 10:24:56 -0600

apache-directory-studio (2.0.0ubuntu1~trusty) trusty; urgency=low

  * Initial Release.

 -- Author name <author@example.com>  Tue, 14 Jul 2015 11:29:30 -0600

Make sure the right distro is put where it says vivid or trusty on your addition to the changelog.

ubuntu1 after the version helps debian and ubuntu not get confused when getting dependencies if you are using an ubuntu package on debian and vice-versa.

Edit the debian/control file making sure to put the right section https://www.debian.org/doc/debian-policy/ch-archive.html#s-subsections , Your name and email, Homepage, Dependencies, Description, and Long Description. Edit the debian/copyright file, delete the comments at the bottom, make sure your name and email are correct and make sure the original copyright holder is added along with the url where you got the tarball from.

Delete the README.Debian and README.source files. Edit the README file.
Write any postinst, postrm, preinst, or prerm scripts. Be aware that you can't run any apt-get commands from these as apt-get is locked when these are run. Script Flow Charts https://wiki.debian.org/MaintainerScripts

If what you unpacked is source material, run ./configure and make on it, but do not run make install. If what you unpacked is already compiled or doesn't need compiling, you need to create an install file in the debian folder that tells it where to put all the folders and files you have extracted in the root of your folder. It would look like this:

android usr/share
applications usr/share

if I want to install the folders into /usr/share where my directory structure looks like

android-studio-1.2.2ubuntu1~vivid
    |
    |android
    |   |stuff
    |
    |debian
    |   |config stuff
    |
    |applications
        |android-studio.desktop   (to add a menu option to launch the program)

In the folder of your source material, build it using

debuild -i -us -uc -b      or      debuild -i -b     if you want to sign the changes folder with a gpg key, it doesn't really matter too much.

It may take a long time, it takes about 40 minutes to make a deb file that is about 1.6 GB or about 8-9 GB of unpacked source material.

If it fails you either need to satisfy dependencies to compile it correctly, it will have some error that a dependency is not met, you can usually get these by apt-getting the package it tells you about except with a -dev at the end. You also might have selected the wrong type when you began, such as "library" instead of "indep binary", if that's the case you will probably have to start over. If you're really unlucky, you will have to mess with the rules file. A random example. http://stackoverflow.com/questions/21142719/debuild-creates-link-instead-of-copying-binary-file#answer-21244740

Your deb file will now be in the root of the git repo or in other words, the parent folder of your source material folder. 

#Further Resources

There is a lot of things to know about Debian packaging and repository maintenance. Unfortunately, my understanding is only surface deep. I would recommend reading the man pages on debuild (creating packages) and reprepro (maintaining the repository). I used the following articles which may be helpful for others, although they are very practically oriented and do not actually explain the theory very well:

    How to use reprepro for a secure package repository on Ubuntu 14.04 https://www.digitalocean.com/community/tutorials/how-to-use-reprepro-for-a-secure-package-repository-on-ubuntu-14-04
    Setting up you own APT repository with upload support http://www.debian-administration.org/article/286/Setting_up_your_own_APT_repository_with_upload_support

For the most thorough documentation, visit Debian itself:

    The Best One --> Debian New Maintainer's Guide https://www.debian.org/doc/manuals/maint-guide/index.en.html
    Debian Policy Manual https://www.debian.org/doc/debian-policy/

    Packaging New Software http://packaging.ubuntu.com/html/packaging-new-software.html
***

***

***
