# Description

This is my story of digging into developing an Image Mapped Input that can support a more detailed "map" by accepting multiple "rectangle" elements with attributes for order clicked / time clicked and so on.
Where stuff is when it comes to Xmodules

The Image Mapped Input stuff is found under the Xmodule "Capa": ~/edx-platform/common/lib/capa/capa/

However, all JavaScript related code is here: ~/edx-platform/common/lib/xmodule/xmodule/js/src/capa/ (clickHandler)

*** The server needs to be restarted for these changes to take effect ***

# Progress so far

At this point, I am allowing for multiple answers (multiple green dots to be placed with their order number written on them) and the time of the dots placed to be recorded to later calculate the the time difference and order in which they were placed.

# TODOs + Working on now

