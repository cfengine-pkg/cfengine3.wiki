# Mission Statement

To produce a high quality, current, Debian native CFEngine package suitable for inclusion directly in Debian stable release.

# Team members
The debian-team consists of an international (everything in alfabetical order) group of volunteers working for companies like Amazon. CFEngine, Google, Normation, SURFsara and Webhuis.
* @bahamat Brian Bennett <bahamat@digitalelf.net>
* @Webhuis Martin Simons <martin@webhuis.nl>
* @basvandervlies Bas van der Vlies <bas.van.der.vlies@surfsara.nl>
* @tzz Ted Zlatanov <tzz@lifelogs.com>
* Bolesław Tokarski <boleslaw.tokarski@opera.com>

# Debian repositories

Both repositories contain the same release:
* git://git.debian.org/git/collab-maint/cfengine3.git
* git://anonscm.debian.org/collab-maint/cfengine3.git

This repository is for development work towards [Debian Stretch](https://www.debian.org/releases/stretch/).

We aim at building a current CFengine release for Debian stable, but it would be helpful to the process if we decide to have a testing branch, or daily build branch, as well. We would add newer versions to the Debian repository each time CFengine releases a version we want to Debianize. Having this approach would prevent us to be in the lagging position like we are now.

# Debian-team repository

The Debian-team agree on using a github repository to support our development process. We will develop the github way thus developers create branches themselves and the Debian-team decide on the merge process.

## Getting set up

Before you can build you'll need to get a copy of the repository and the requisite branches.

    git clone https://github.com/cfengine-pkg/cfengine3.git
    cd Cfengine-debian
    git checkout -b pristine-tar origin/pristine-tar
    git checkout -b upstream origin/upstream
    git checkout master

# Building the package

There are a few tools that to be used to import source packages,  devtools should be installed. Issuing  git-import-*, just use that with the --pristine-tar option and it will import the newest source version to the master branch and then it will merge the master branch into debian.
### Build Prerequisites
This version includes some new build dependencies. You will need the following packages in order to build.

    apt-get install build-essential autotools-dev libssl-dev flex bison \
    libpcre3-dev dh-autoreconf liblmdb-dev libpam0g-dev libvirt-dev libacl1-dev \
    libmysqlclient-dev libpq-dev libxml2-dev quilt git-buildpackage

### Building

To build the deb, first make sure you're on the `master` branch then build.

    git checkout master
    git buildpackage -uc -us

### Importing a new upstream version

1. Download the tar ball from cfengine.com
2. Import a pristine tar
3. Update the changelog

<!-- -->

    git import-orig --pristine-tar ~/cfengine-3.6.5.tar.gz
    debchange -v 3.6.5

You're now ready to build.

## Bugs

We are tracking our issues here: https://github.com/cfengine-pkg/cfengine3/issues?state=open

### Issue label guidelines

* `jessie` tag is for bugs that only exist in jessie.
* `stretch` tag is for bugs that only exist in stretch.
* `upstream` tag is for bugs that need to be filed in cfengine/core as well as here.
* `filed-up` means the bug has been filed upstream. File upstream before marking an issue as resolved!! We don't want to lose them!
* `packaging` tag is for bugs that only affect packaging (i.e., in the `debian` directory, excluding `debian/patches`).
* `bug` is for all bugs so they can be clearly called out.
* `build` is for any bug that breaks the build and are the highest priority bugs. Repeat after me, "I will not break the build."

# Details

## Tracking Remotes

Jessie was released with 3.6.2. We should track both Debian Jessie updates as well as cfengine-community updates. This should make it easier to merge/reconcile for the Stretch freeze.

Antonio Radici is our Debian Developer point of contact. Feel free to sign up as a Debian developer and apply for co-authorship of cfengine3, or upload NMUs.

## NMU
The official Debian point of view with regards to NMU is:

A non-maintainer upload (NMU) is an upload of a package to the debian archive by a developer who is not the maintainer of the package. This should usually not be the case, but in special cases (such as for RC bugs, when the maintainer does not respond to the bug report) it is allowed. See [https://wiki.debian.org/NonMaintainerUpload Non Maitainer Upload].