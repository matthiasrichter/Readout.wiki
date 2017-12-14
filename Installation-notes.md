checking with alidoctor, the motif package is missing

Installing packages
```
    libmrm4 libuil4 uil
    libmotif-dev libmrm4 libuil4 uil
```

Installing readout with `defaults-o2`
```
alibuild/aliBuild build Readout --defaults o2
```
error: `dim` package requires `gmake`

On Ubuntu and probably other linux distributions as well, `make` is actually `gmake`, setting soft link helps

Could not needed the latest version of `Common-O2`, but could not compile on Ubuntu, see https://github.com/AliceO2Group/Common/pull/4