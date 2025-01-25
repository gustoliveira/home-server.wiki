### 24 Jan 2025, 12:19
#### xml document error after upgrade

I was not being able to access any resource from media stack (jellyfin, radarr, sonarr, etc).

This problems happened after fill all available memory.

Solution was to:
1. Remove unused files to clear space.
2. Stopped jellyfin container
3. Deleted (empty) migrations.xml file
4. Edited system.xml: changed <IsStartupWizardCompleted> from true to false
5. Stared up jellyfin container, all worked as before (no startup wizard or anything)

Source: https://forum.jellyfin.org/t-xml-document-error-after-upgrade?pid=29940#pid29940



