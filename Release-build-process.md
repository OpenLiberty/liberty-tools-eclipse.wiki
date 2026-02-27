(Sorry... most of this information is usable to IBM-employees only)

### 1. Run the test build in Jenkins (Optional)

https://hyc-liberty-tools-team-jenkins.swg-devops.com/job/liberty-tools-eclipse-test/ 

The test build runs our suite of tests on Linux. It is configured to run every Saturday. If no code changes have been delivered since then and the latest run is passing, there is no need to run these again. 

### 2. Run the release build in Jenkins 

https://hyc-liberty-tools-team-jenkins.swg-devops.com/job/liberty-tools-eclipse-release/ 

The release build does the following:
1. Clones and builds the latest content from this git repository
1. Signs the repository content
1. Outputs the signed repository directory and repository zip

### 3. Download and manually test

The release build already runs all of our test scenarios on Linux. The only required testing at this point is to make sure the tool installs without the "Installing unsigned content" prompt (we have yet to figure out how to automate this check).

### 4. Upload the repository directory and repository.zip to DHE

1. SFTP using IBM intranet id to ibmdl.dhe.ibm.com
1. CD to /www/stage/export/pub/software/openliberty/liberty-tools-eclipse
1. If there is not a breaking change between Eclipse IDE versions, go to the most current IDE directory (e.g. 4.35). If there is a breaking change between Eclipse IDE versions, create a new directory for the targeted Eclipse IDE version along with a latest directory
1. Make new directory for the new LTE version
1. Transfer `repository/` and `repository.zip` to the new directory and the `latest/` directory
1. Wait for sync to public site: https://public.dhe.ibm.com/ibmdl/export/pub/software/openliberty/liberty-tools-eclipse/ (should occur every hour)

### 5. Create new entry in Eclipse Marketplace

1. Log in to https://marketplace.eclipse.org/content/liberty-tools
1. Click "Edit" on marketplace entry
1. Update the latest "Solution Version". There are many solutions listed here. The only one we need to modify is the last one that is using the "latest" directory in DHE. Two updates need to be made: 1. Change the version to our new version. 2. Check the box for the latest targeted Eclipse IDE release. Scroll down and click "Update". 

### 6. Create git tag and release

1. Check out latest in local git main branch
1. `git tag <tag_name>` e.g. `git tag liberty-tools-0.9.0.202305051539`
1. `git push origin <tag_name>`
1. Click on "Draft new release" here: https://github.com/OpenLiberty/liberty-tools-eclipse/releases
1. Select newly created tag, add title and description (following previous releases)
1. Change name of `repository.zip` to full name e.g. `io.openliberty.tools.update.eclipse-repository-0.9.0.202305051539.zip` and attach to release
