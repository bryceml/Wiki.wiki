===Build Package===
If a .deb is available to download that someone else already packaged and you don't need to customize it, just upload it as is with reprepro and skip these steps.

Before you can run some of the things you will need to to build a package you will need to set up your defaults with:
<pre>
$ cat >>~/.bashrc <<EOF
DEBEMAIL="your.email.address@example.org"
DEBFULLNAME="Firstname Lastname"
export DEBEMAIL DEBFULLNAME
EOF
$ . ~/.bashrc
</pre>
First download the source tarball and put it in your working folder.  Then extract it into a new folder in your working folder.  Rename this folder to an official name with correct version number in the format:
<pre>
android-studio-1.3-2ubuntu1~vivid
                                                  | optional for ubuntu only packages| optional for debian only packages | optional, used if a different version of debs for different distros of the same source tarball track of
                                                  |                                  |                                   |  are used to help keep what is what, kind of like a comment  
where |--packagename--| - |upstream version number| - |     debian deb version       | ubuntu | ubuntu deb version       | ~ | distro |
       android-studio   -         1.3               -              2                   ubuntu           1                  ~    vivid



                                                                         deb versions count from 1
</pre>
for our ubuntu repo I would name it:
<pre>
android-studio-1.3ubuntu1~vivid
</pre>
go to the folder you just renamed and run the command
<pre>
dh_make --native           or         dh_make --indep --native        to automatically choose indep binary in the next step
</pre>
choose the correct type of package you are making.  I find
<pre>
indep binary
</pre>
to be the most forgiving.

You must write a changelog in the <b>debian/changelog</b> file.  Do this in the folder of your source material using: 
<pre> 
dch -i --Dist=vivid -u low                  |  dch -a --Dist=vivid -u low
                                            |
for another release of the same source      |  for an initial release
</pre>

It should look something like:
<pre>
apache-directory-studio (2.0.0ubuntu1~vivid) vivid; urgency=low

  * Repackaging for ubuntu vivid. 

 -- Author Name <author@example.com>  Tue, 04 Aug 2015 10:24:56 -0600

apache-directory-studio (2.0.0ubuntu1~trusty) trusty; urgency=low

  * Initial Release.

 -- Author Name <author@example.com>  Tue, 14 Jul 2015 11:29:30 -0600
</pre>

Make sure the right distro is put where it says <b>vivid</b> or <b>trusty</b> on your addition to the changelog.

ubuntu1 after the version helps debian and ubuntu not get confused when getting dependencies if you are using an ubuntu package on debian and vice-versa.

Edit the <b>debian/control</b> file making sure to put the right <b>[https://www.debian.org/doc/debian-policy/ch-archive.html#s-subsections section,] Your name and email, Homepage, Dependencies, Description, and Long Description.</b>
Edit the <b>debian/copyright</b> file, <b>delete the comments</b> at the bottom, make sure your <b>name</b> and <b>email</b> are correct and make sure the <b>original copyright holder</b> is added along with the <b>url</b> where you got the tarball from.

Delete the <b>README.Debian</b> and <b>README.source</b> files.
Edit the <b>README</b> file.<br>
Write any <b>postinst, postrm, preinst, or prerm</b> scripts.  Be aware that you can't run any apt-get commands from these as apt-get is locked when these are run.
[https://wiki.debian.org/MaintainerScripts Script Flow Charts]

If what you unpacked is source material, run <b>./configure</b> and <b>make</b> on it, but <u>do not run make install</u>.  If what you unpacked is already compiled or doesn't need compiling, you need to create an <b>install</b> file in the debian folder that tells it where to put all the folders and files you have extracted in the root of your folder.  It would look like this:
<pre>
android usr/share
applications usr/share
</pre>
if I want to install the folders into /usr/share
where my directory structure looks like
<pre>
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
</pre>

In the folder of your source material, build it using 
<pre>
debuild -i -us -uc -b      or      debuild -i -b     if you want to sign the changes folder, it doesn't really matter.
</pre>

It may take a long time, it takes about 40 minutes to make a deb file that is about 1.6 GB or about 8-9 GB of unpacked source material.

If it fails you either need to satisfy dependencies to compile it correctly, it will have some error that a dependency is not met, you can usually get these by apt-getting the package it tells you about except with a <b>-dev</b> at the end.  You also might have selected the wrong type when you began, such as "library" instead of "indep binary", if that's the case you will probably have to start over.  If you're really unlucky, you will have to mess with the rules file. [http://stackoverflow.com/questions/21142719/debuild-creates-link-instead-of-copying-binary-file#answer-21244740 A random example.]

Your deb file will now be in the root of the git repo or in other words, the parent folder of your source material folder.

==Further Resources==
There is a lot of things to know about Debian packaging and repository maintenance. Unfortunately, my understanding is only surface deep. I would recommend reading the man pages on <code>debuild</code> (creating packages) and <code>reprepro</code> (maintaining the repository). I used the following articles which may be helpful for others, although they are very practically oriented and do not actually explain the theory very well:
* [https://www.digitalocean.com/community/tutorials/how-to-use-reprepro-for-a-secure-package-repository-on-ubuntu-14-04 How to use reprepro for a secure package repository on Ubuntu 14.04]
* [http://www.debian-administration.org/article/286/Setting_up_your_own_APT_repository_with_upload_support Setting up you own APT repository with upload support]
For the most thorough documentation, visit Debian itself:
* The Best One --> [https://www.debian.org/doc/manuals/maint-guide/index.en.html Debian New Maintainer's Guide]
* [https://www.debian.org/doc/debian-policy/ Debian Policy Manual]

* [http://packaging.ubuntu.com/html/packaging-new-software.html Packaging New Software]
