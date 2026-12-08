# SunOS_Utilities
Repository with freeware utilities I have gathered that can be compiled in SunOS 4.

I am gathering up old sources for items that were available for SunOS 4 back in the day and am placing them here for anyone who may need them.
I have organized things a bit, or tried to:

First, the mkcd script can be used to generate a CD image of the contents under the items directory. It requires the genisoimage command to work.

Under the items directory you'll find:

comp.sources.unix - This is an archive if usenet articles containing various sources for utilities. There is an extract script there as well but
                    it really doesn't work very reliably so use with caution.

packages -          Here we have binary packages (tarballs really) of utilities I have already built under SunOS. They should be ready to be installed.

src -               This contains the directory trees of utilities that have been extracted and built.

tarballs -          Here you will find tarballs for source trees that have been extracted from the usenet archive, or found elsewhere.
                    These are the original source trees  for each utility.
