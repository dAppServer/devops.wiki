# Lethean Build

## Compiling libs

Inherits from `docker pull lthn/build:wallet-linux-base`

Filesystem Snapshot must be performed in all `${lib}.Dockerfile` compiles.

### Example Filesystem Snapshot Start
* [Example Filesystem Snapshot Start](https://github.com/letheanVPN/build/runs/4906303844?check_suite_focus=true#step:6:176)
```bash
find /usr -type f > /files-to-delete.txt
```


### Example Filesystem Snapshot Stop
* [Example Filesystem Snapshot Stop](https://github.com/letheanVPN/build/runs/4906303844?check_suite_focus=true#step:6:1814)
```bash
cat /files-to-delete.txt | xargs rm -f
```
