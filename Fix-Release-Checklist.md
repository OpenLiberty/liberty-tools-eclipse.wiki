## Checklists
(From https://github.com/OpenLiberty/liberty-tools-eclipse/wiki/Fix-Release-Checklist)
### Dependencies
* [ ] Update LCLS Dep?
* [ ] Update LSP4MP?
* [ ] Update LSP4Jakarta?
* [ ] Update JDT-LS (use latest version that supports the target platform (see [JDT-LS changelog](https://github.com/eclipse-jdtls/eclipse.jdt.ls/blob/main/CHANGELOG.md))
* [ ] Update lsp4e/lsp4j deps?  This may not be necessary, but we have lsp4j defined in our target-platform and in category.xml. This is included with the Eclipse IDE and our strategy is to stay current with what is shipped with the IDE. LSP4E had been manually defined in our plugin in the past since we needed a specific version, but no longer. For now, let's keep lsp4j defined and just update it to what is shipped with Eclipse. 
* [ ] Update other Category.xml / feature.xml deps?
### Issue Tracking
* [ ] All items completed for this release? (Check Project Board)
* [ ] Epic issue (this issue)
### Test Level
* [ ] target platform file (copy from last version, update URLs, Ctrl+Space to populate new versions, try to align version with target Eclipse install like with Mend scan contents)
* [ ] default level in POM
* [ ] default level GHA
* [ ] default level Jenkins
* [ ] Manual test against latest Eclipse release (N+1) to catch issues ahead of time for next release
### Other releng 
(See https://github.com/OpenLiberty/liberty-tools-eclipse/wiki/Release-build-process)
* [ ] Mend OSS dependency and app scans (https://github.ibm.com/liberty-dev-ex/liberty-tools-eclipse/wiki/To-do-an-updated-scan)
* [ ] Update URL list in [AMA-DT repo](https://github.ibm.com/wca-java/app-mod-eclipse-extension/blob/main/resources/airgap/mirror_p2_repositories.sh#L28) for updated LTE dependencies.
* [ ] Update NOTICES file after dep scan
* [ ] Doc updates
* [ ] Eclipse Marketplace entry
* [ ] Update [CHANGELOG.md](https://github.com/OpenLiberty/liberty-tools-eclipse/blob/main/CHANGELOG.md).  (Try GH 'compare', e.g. [this](https://github.com/OpenLiberty/liberty-tools-eclipse/compare/liberty-tools-23.0.9.202309271814...liberty-tools-23.0.12.202311281452).)
* [ ] FINALLY - tag/release in Git/GitHub