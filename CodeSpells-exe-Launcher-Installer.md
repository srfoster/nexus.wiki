The code for the Launcher Installer is in a lightweight Racket file in your locally cloned Nexus repo found at: `nexus/nexus-client/Installer/CodeSpells.rkt`. DO NOT ADD STUFF TO THIS FILE, unless absolutely necessary. Most logic for the Launcher should be in [CodeSpells Launcher Logic](https://github.com/srfoster/nexus/wiki/CodeSpells-Launcher-Logic), which this program fetches from AWS. 

This Launcher Installer is distributed as a signed exe file, and many users may think of this file as CodeSpells itself, since its the first and only exe downloaded from the CodeSpells website. It takes the user through a traditional wizard installation of the [CodeSpells Launcher](./CodeSpells-Launcher). The CodeSpells Launcher is what actually downloads versions of CodeSpells and manages them for the user.

# Development




# Production