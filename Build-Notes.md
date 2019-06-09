This repository is now set up for CI building using Travis CI.  While things are not automatically built off of upstream source, it's fairly automated now.  The following procedure should initiate an update of the packages in packagecloud.io.

1.  Check out a copy of the NWDR Repository:<br/>`git clone git@github.com:/nwdigitalradio/direwolf.git`
2.  Set a remote for upstream sources:<br/>`git remote add upstream https://github.com/wb2osz/direwolf.git`
3.  Fetch a copy of the upstream master branch:<br/>`git fetch upstream master`
4.  Rebase our master on top of the new source:<br/>`git checkout master`<br/>`git rebase upstream/master`
5.  Rebase the debian branch on top of the new source:<br/>`git checkout debian`<br/>`git rebase master`
6.  Rebase the build branch on top of the new source:<br/>`git checkout travisci-armhf`<br/>`git rebase debian`
7.  Push your changes back to the NWDR Repository:<br/>`git push --all --force`

When the travisci-armhf branch changes, Travis will automatically pick that up and begin the build process.  Current build times are around 15 minutes, and the packages will automatically be uploaded to our repository at packagecloud.io.