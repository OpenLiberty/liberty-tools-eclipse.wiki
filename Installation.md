I can run this command to install a locally-built repo... unzipped (NOT in repository.zip form) to location: `/home/ibmadmin/unz`


```bash
./eclipse -nosplash -application org.eclipse.equinox.p2.director -repository \
file:////home/ibmadmin/unz,\
https://download.eclipse.org/lsp4jakarta/releases/0.1.1/repository,\
https://download.eclipse.org/lsp4mp/releases/0.7.0/repository,\
https://download.eclipse.org/jdtls/milestones/1.25.0/repository,\
https://download.eclipse.org/releases/2023-09 \
-installIU io.openliberty.tools.eclipse.feature.group
```