# shell-scripts
Some shell scripts we use at SURFsara.

## dell

### dell-tsr
A script that uses racadm to create a Dell Technical Support Report. This can also be done through the iDrac interface, but this script does it on the command line. If an email address is provided on the command line, the report is sent when it is complete.

## watch-diff
Runs the given command repeatedly and reports any changes in its output.

## check-libvirt-resources
Checks on specified hosts how many resources (cores, RAM, disk) are available. Example output:

```
# check-libvirt-resources panther{1..6} tiger{1..6}
HOST                     VOLDOET   SCORE  CORES vrij/max RAM vrij/max           DISK vrij/totaal       VM's aan/totaal
panther4                 ja        95.3%  64/64          243.9GiB/249.0GiB      327.3GiB/343.4GiB      0/0
tiger5                   ja        62.5%  40/64          212.0GiB/249.0GiB      444.5GiB/590.0GiB      3/5
tiger2                   ja        44.7%  40/64          205.4GiB/249.0GiB      175.8GiB/393.2GiB      4/5
panther3                 ja        43.8%  28/64          165.4GiB/249.0GiB      191.8GiB/343.4GiB      3/4
tiger1                   ja        41.1%  38/64          177.8GiB/249.0GiB      282.9GiB/688.4GiB      3/4
panther1                 ja        37.5%  24/64          111.7GiB/249.0GiB      13.3TiB/14.6TiB        3/5
tiger4                   ja        32.6%  40/64          209.0GiB/249.0GiB      31.9GiB/97.9GiB        3/3
panther5                 ja        18.8%  12/64          130.5GiB/249.0GiB      197.3GiB/513.0GiB      5/6
tiger6                   ja        12.5%  8/64           129.4GiB/249.0GiB      380.0GiB/879.2GiB      5/6
panther6                 nee       -9.1%  2/64           -22.6GiB/249.0GiB      109.8GiB/461.6GiB      3/5
                                 tekort: RAM
tiger3                   nee      -28.1%  -18/64         50.3GiB/249.0GiB       416.4GiB/879.2GiB      4/9
                                 tekort: cores
panther2                 nee     -112.5%  -72/64         22.9GiB/249.0GiB       13.5TiB/14.6TiB        4/8
                                 tekort: cores

Beste kandidaat: panther4 (score 95.3%)
```
