# Welcome to the fstabedit wiki!
fstabedit attempts to ease the editing of the filesystem table (/etc/[fstab](http://man7.org/linux/man-pages/man5/fstab.5.html)).  

## Goals:
* Present the user with the current filesystem table as a clickable list.
* Present a menu for the user with options:
    * Create:
        * A new filesystem
        * a new filesystem table.
    * Open a different filesystem table
    * Save
        * Save the current filesystem table when changes have been made 
        * Save the current filesystem table to a different location.
    * Show the current file as it exists or would exist after changes, on disk.

* Present an editor for each entry where entries are broken into the six fields defined in [fstab](http://man7.org/linux/man-pages/man5/fstab.5.html)(5). A seventh pseudo-field is added of *device type* which is determined from parsing the *fs_spec* field containing a device, label, uuid,etc. This is done so the node field, on screen, can try to make either a reasonable guess or show a list of partitions based on that type. Provide a means to select the filesystem type from all known types on the target system. 
* Provide online help


