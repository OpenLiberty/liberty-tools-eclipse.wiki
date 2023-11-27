## NOTES

* We need to produce the NOTICES for everything we package and ship, but NOT content that is merely a dependency.  
  * For the "uber JARs" we need to therefore include **transitive** dependencies.  
  * OTOH, for things like the jakarta.jdt, microprofile.jdt bundle JARs, which do not ship their dependencies because they function as Eclipse plugins and import their dependencies from other bundles in the Eclipse install, we are covered by simply declaring a dependency on the LSP4Jakarta, LSP4MP projects, respectively, and do not need to worry about transitive dependencies.

There are currently 4 uber JARs we pull into Liberty Tools Eclipse: 1) LCLS (liberty-ls, for bootstrap.properties, server.env);  2) LCLS lemminx extension;  3) mp.ls; 4) jakarta.ls

### STEPS

Since we have settled down a bit at this point, we should leverage the existing work we've done and think about this as more of a "delta" 

1. Do `dependency:tree` 1. m from each individual repo (not from consuming tycho)..diff prev. release vs. current
2. only consider 'compile' deps
3. Some dep entries are currently "version-sensitive"..some aren't
   EPL - update source link, per version
   CDDL - same, but just javax.activation so likely no new entries
   Unicode - same, but just unicode so likely no new entries
    ---
   BSD - 1x/year - update copyright year
   LGPL - 1x/year - update copyright year but just
     org.jboss.logging:jboss-logging-processor | Copyright (C) 1991, 1999 Free Software Foundation, Inc
      Not sure it's even being used but not worth removing
   MIT - 1x/year - update copyright year
    ---
   ASL - nothing to update
    ---
3. don't rely on mdt w/ tycho?
4. could've just started w/ LCLS, but this seemed like a "double-check"
5. double-check sampling by jar tf of lsp4e 'servers' dir
6. should be a superset of NOTICES in LSP4Jakarta, LCLS...but isn't quite