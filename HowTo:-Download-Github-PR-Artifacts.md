## On Github select the PR

### 1. Go to PR page with the first tab "Conversation"
### 2. Find the last commit line showing a green check-mark at the end, this indicates a successful build

![](images/github-pr-artifacts-1.png)

## Jump to Circle CI which is running the builds

### 3. Click on that green check-mark which will open a menu listing all the automatic processes started after the code changes were pushed to the repository.
### 4. Find the one named "CircleCI branch build"
### 5. Click on the "Details" opens a list of different builds

![](images/github-pr-artifacts-2.png)

### 6. Select the build, e.g Windows/MXE or Linux/AppImage and jump to the CircleCI website clicking that link

Due to limitations on macOS builds, only a selected number of PRs are built for macOS. In that case, the list will also have a matching link.

![](images/github-pr-artifacts-3.png)

### 7. On the CircleCI website, select the "Artifacts" tab which will show a list of download links

For Windows both the Installer and ZIP files are provided, for Linux the AppImage can be downloaded.

![](images/github-pr-artifacts-4.png)
