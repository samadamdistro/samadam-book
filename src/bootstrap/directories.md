# Bootstrap the root directory layout

Before building, we first need to create a FHS-compliant root filesystem, as well as the initial versions of all of the essential files needed by programs.

Our approach to this will be different than in Linux From Scratch. Instead of doing this manually each time, we will create a package that consists of the required directories and files we need.
