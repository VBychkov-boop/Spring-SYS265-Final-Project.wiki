### DFS Group Policy - DFS Profile + Home Directory Redirection

### DFS Share Setup

## Create Directory on DFS01-B1

```Powershell
$ProfilesPath = "C:\DFS\Profiles"
$HomePath     = "C:\DFS\Home"

New-Item -ItemType Directory -Path $ProfilesPath -Force
New-Item -ItemType Directory -Path $HomePath -Force
```