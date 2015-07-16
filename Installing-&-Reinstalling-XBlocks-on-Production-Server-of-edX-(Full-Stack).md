# Installing an XBlock
A good resource on this is found from the edX github page here: https://github.com/edx/edx-platform/wiki/Installing-a-new-XBlock  

The most important part of this article is located here: https://github.com/edx/edx-platform/wiki/Installing-a-new-XBlock#install--update-a-xblock  

The simplest way to install an XBlock is a follows:

`sudo -u edxapp /edx/bin/pip.edxapp install yourXBlock/`

## Upgrading/Updating an XBlock
To upgrade or update an existing XBlock, use the --upgrade --no-deps flags.

`sudo -u edxapp /edx/bin/pip.edxapp install --upgrade --no-deps yourXBlock/`

**Make sure to type in "--no-deps" as well, otherwise the upgrade process will also upgrade all dependencies, which may break the edX installation!**

After this, you should restart the edxapp, commands for this are found here: https://github.com/edx/configuration/wiki/edX-Managing-the-Full-Stack#restarting-services  

as well as recompile the assets, commands found here: https://github.com/edx/configuration/wiki/edX-Managing-the-Full-Stack#compile-assets-manually  

This step is very useful when you have modified an installed XBlock and want the new features (especially its assets - css/js/templates) to start working in the Production Stack  

Hope this helps, let me know if there are any issues and feel free to add more info on this