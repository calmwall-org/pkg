# CalmWall — updates

Routers with CalmWall get their updates from here. You don't need to open
this page: CalmWall checks for updates by itself.
To download CalmWall, go to https://calmwall.org.

## Is it really CalmWall?

Every update here is signed. A router installs it only if the signature
matches this key:
```
97ed dcc1 d6d0 dca3 63db 164a a26f a887
bd98 fac1 6c16 f192 631e c519 d43c 4efb
```

You'll find the same key on https://calmwall.org/verify and on the Updates
page in CalmWall. If it is different, don't install anything and write to
security@calmwall.org.

## Check the image

Put the image, `SHA256SUMS` and `SHA256SUMS.minisig` in one folder.
Check the signature first, then the image.
minisign: https://github.com/jedisct1/minisign/releases

Windows (PowerShell):
```
.\minisign.exe -Vm SHA256SUMS -P RWRQEWrcciSXv0MgX05uD7odytCEc1XPNR9egAGUCYZrkivU5BEtxqe/
Get-FileHash calmwall-*.img.bz2 -Algorithm SHA256
```
The hash must match the image's line in `SHA256SUMS`.

macOS:
```
minisign -Vm SHA256SUMS -P RWRQEWrcciSXv0MgX05uD7odytCEc1XPNR9egAGUCYZrkivU5BEtxqe/
shasum -a 256 -c --ignore-missing SHA256SUMS
```

Linux:
```
minisign -Vm SHA256SUMS -P RWRQEWrcciSXv0MgX05uD7odytCEc1XPNR9egAGUCYZrkivU5BEtxqe/
sha256sum -c --ignore-missing SHA256SUMS
```

If a check fails, don't use the image.

## Install on an existing OPNsense

CalmWall installs on a router that already runs OPNsense 26.7 or newer
(amd64). Nothing is erased. For a clean router, use the image instead.

### 1. Download and check
Download `os-calmwall-<version>.pkg`, `SHA256SUMS` and `SHA256SUMS.minisig`
from https://calmwall.org into one folder. Check the signature first, then
the package. minisign: https://github.com/jedisct1/minisign/releases

Windows (PowerShell):
```
.\minisign.exe -Vm SHA256SUMS -P RWRQEWrcciSXv0MgX05uD7odytCEc1XPNR9egAGUCYZrkivU5BEtxqe/
Get-FileHash os-calmwall-*.pkg -Algorithm SHA256
```
The hash must match the package's line in `SHA256SUMS`.

macOS:
```
minisign -Vm SHA256SUMS -P RWRQEWrcciSXv0MgX05uD7odytCEc1XPNR9egAGUCYZrkivU5BEtxqe/
shasum -a 256 -c --ignore-missing SHA256SUMS
```

Linux:
```
minisign -Vm SHA256SUMS -P RWRQEWrcciSXv0MgX05uD7odytCEc1XPNR9egAGUCYZrkivU5BEtxqe/
sha256sum -c --ignore-missing SHA256SUMS
```

If a check fails, do not install.

### 2. Install
- Back up the router's settings (System › Configuration › Backups).
- SSH must be on, with root login allowed (System › Settings ›
  Administration › Secure Shell).

Copy the package to the router and install it as root (use your file name
and your router's address):
```
scp os-calmwall-0.5.0.pkg root@192.168.1.1:/tmp/
ssh root@192.168.1.1 pkg add /tmp/os-calmwall-0.5.0.pkg
```

### 3. Open CalmWall
Reload OPNsense and open CalmWall › Open CalmWall.
On a fresh OPNsense the setup wizard starts. On a router you already set
up, CalmWall shows **This router is already set up**. Press **Just look**:
it opens in View only, shows the current state and changes nothing.

From then on, the router checks for CalmWall updates every day and shows
them on the **Updates** page. It installs an update only if its signature
matches the CalmWall key (the update address and the key come with the
package). You can turn SSH off again after the install.

## Licence

CalmWall © 2026 calmwall-org. All rights reserved.
OPNsense® is a trademark of Deciso B.V.
