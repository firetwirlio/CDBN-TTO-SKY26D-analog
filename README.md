# USB-C PD bench PSU controller

Tiny Tapeout SKY26D submission repository for the four-switch buck-boost controller. The datasheet describes the digital pins, external converter, on-chip voltage ADC and a gate-disabled bring-up test. [Project datasheet](docs/info.md)

The GDS workflow expects the signed-off layout at `gds/tt_um_cdbn_psu.gds` and its matching routing abstract at `lef/tt_um_cdbn_psu.lef`. The documentation and interface can be reviewed before those physical views arrive.

The GDS workflow checks candidate artifacts on pushed branches. A successful precheck on the default branch also publishes that layout to the project viewer.
