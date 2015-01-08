# Installing an XBlock
A good resource on this is found from the edX github page here: https://github.com/edx/edx-platform/wiki/Installing-a-new-XBlock  

The most important part of this article is located here: https://github.com/edx/edx-platform/wiki/Installing-a-new-XBlock#install--update-a-xblock  

*** Note that using the "--upgrade" option will upgrade all the packages required for the XBlock as well and might break the edX installation thus   
**DO NOT USE THE `--upgrade` OPTION!**

## Reinstalling an XBlock
Instead you can use these commands:

` sudo -u edxapp /edx/bin/pip.edxapp uninstall yourXBlock/ `  

` sudo -u edxapp /edx/bin/pip.edxapp install yourXBlock/ `  

and that should do the trick. After this, you should restart the edxapp, commands for this are found here: https://github.com/edx/configuration/wiki/edX-Managing-the-Full-Stack#restarting-services  

as well as recompile the assets, commands found here: https://github.com/edx/configuration/wiki/edX-Managing-the-Full-Stack#compile-assets-manually  

This step is very useful when you have modified an installed XBlock and want the new features (especially its assets - css/js/templates) to start working in the Production Stack  

Hope this helps, let me know if there are any issues and feel free to add more info on this