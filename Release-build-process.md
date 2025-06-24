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

1. SFTP using IBM intranet id to [w3-transfer.boulder.ibm.com](http://w3-transfer.boulder.ibm.com/)
1. CD to /www/stage/export/pub/software/openliberty/liberty-tools-eclipse
1. If there is not a breaking change between Eclipse IDE versions, go to the most current IDE directory. If there is a breaking change between Eclipse IDE versions, create a new directory for the targeted Eclipse IDE version along with a latest directory
1. Make new directory for the new LTE version
1. Transfer `repository/` and `repository.zip` to the new directory and the `latest/` directory
1. Wait for sync to public site: https://public.dhe.ibm.com/ibmdl/export/pub/software/openliberty/liberty-tools-eclipse/ (should occur every hour)

### 5. Create new entry in Eclipse Marketplace

1. Log in to https://marketplace.eclipse.org/content/liberty-tools
1. Click "Edit" on marketplace entry
1. Create new "Solution Version" for the new version being added (Add link to DHE public site)

### 6. Create git tag and release

1. Check out latest in local git main branch
1. `git tag <tag_name>` e.g. `git tag liberty-tools-0.9.0.202305051539`
1. `git push origin <tag_name>`
1. Click on "Draft new release" here: https://github.com/OpenLiberty/liberty-tools-eclipse/releases
1. Select newly created tag, add title and description (following previous releases)
1. Change name of `repository.zip` to full name e.g. `io.openliberty.tools.update.eclipse-repository-0.9.0.202305051539.zip` and attach to release
