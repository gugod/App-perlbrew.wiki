(This is only a documentation draf, there are no implementation whatsoever)

## Description

The 'perlbrew cpan' command help manage different set of cpan module installations within one perl.

## Usage Example

    # List cpan sets inside current perl.
    perlbrew cpan list

    # Install into the current cpan set, if not, it'll be the "default"
    perlbrew cpan install Task::Jifty

    # Creates a new cpan set name 'webdev'
    perlbrew cpan newset webdev
    perlbrew cpan switch webdev
    perlbrew cpan install Task::Jifty
