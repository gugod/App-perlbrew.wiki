## Description

Since 0.21, the `current` symlink is ditched in favor of bash-based multi-user support. However, the change discourage non-interactive uses of perlbrew because people will have to put the versioned path in shebang, which makes it troublesome when it is time to switch to different perl for those program.

An 'alias' command is introduced to generalize the need. `current` symlink is no longer a special one, but just a name specified by users.

## Synopsis

    # essentially ln -s perl-5.14.0 current.
    #     should fail if 'current' already exists.
    perlbrew alias perl-5.14.0 current

    # -d for delete
    perlbrew alias -d current

    # -r for rename
    #     should fail if `main` already exists.
    perlbrew alias -r current main

    # -f for force override
    perlbrew alias -f perl-5.14.0 current
