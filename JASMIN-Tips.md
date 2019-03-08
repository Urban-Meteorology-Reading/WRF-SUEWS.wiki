# JASMIN Tips

This page collects tips for using JAMSIN cluster.

### Q: Runing WRF: `Stack memory problem`

If you see a `Segmentation fault error` after a short time of running wrf.exe, there is a possibility (not always) that there is an insufficient stack memory. A possible fix for this problem is:
```bash
ulimit -s unlimited
```
see: https://github.com/Urban-Meteorology-Reading/WRF-SUEWS/issues/23#issue-418695710