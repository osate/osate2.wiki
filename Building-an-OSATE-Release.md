**Needs to be updated**

Update additional repositories to correct versions!

repository project: category.xml

may need to patch .m2/repository/org/apache/maven/plugins/maven-jarsigner-plugin/3.1.0/maven-jarsigner-plugin-3.1.0.pom
```
    <dependency>
      <groupId>org.sonatype.plexus</groupId>
      <artifactId>plexus-sec-dispatcher</artifactId>
      <version>1.4</version>
    </dependency>
+    <dependency>
+      <groupId>org.codehaus.plexus</groupId>
+      <artifactId>plexus-xml</artifactId>
+    </dependency>
```

Update maven dependencies before building the release!

```bash
NEW_VERSION_NO=2.18.0
NEW_VERSION=$NEW_VERSION_NO.vfinal
NEXT_VERSION=2.19.0-SNAPSHOT

GIT_ROOT=$HOME/git/osate_$NEW_VERSION_NO-build

mkdir -p $GIT_ROOT
cd $GIT_ROOT

# set up correct maven version
mvn wrapper:wrapper -Dmaven=3.9.9
alias mvn=$GIT_ROOT/mvnw

# clone repo
git clone git@github.com:osate/osate2

# create release branch
cd $GIT_ROOT/osate2
git checkout -b $NEW_VERSION_NO

# update OSATE version (use tycho version from main pom)
mvn org.eclipse.tycho:tycho-versions-plugin:4.0.13:set-version -Dartifacts=osate2.main-pom -DnewVersion=$NEW_VERSION -Dproperties=osate.version

#################
# set version in help and product plugin to $NEW_VERSION
# pom, manifest, product files
#################
mvn org.eclipse.tycho:tycho-versions-plugin:4.0.13:set-version -Dartifacts=org.osate.help -DnewVersion=$NEW_VERSION -Dproperties=osate.version
mvn org.eclipse.tycho:tycho-versions-plugin:4.0.13:set-version -Dartifacts=org.osate.branding.osate2 -DnewVersion=$NEW_VERSION -Dproperties=osate.version


# commit new version
cd $GIT_ROOT/osate2
git add .
git commit -m"Set OSATE version to $NEW_VERSION"

# new stable update site URL
cd $GIT_ROOT/osate2/releng/org.osate.build.product
sed -i "s/osate\/testing\/updates/osate\/stable\/${NEW_VERSION_NO}\/updates/" osate.product

# and commit the change
git add osate.product
git commit -m"Set update site to new version"

# build for all platforms
# note: passwords are encrypted here
cd $GIT_ROOT/osate2
mvn clean verify -Pfull -U -Dtycho.localArtifacts=ignore -Djgit.dirtyWorkingTree=error \
    -Djavadoc=true \
    -Dsign=true -Djarsigner.keystore=file:///home/lw/.pki/codesign.pkcs12 \
    -Djarsigner.storepass=wis18{n824hiOUTfUHUZUWe0HAyDPG3P6ZoL4/FqdUvgnk+j8=} \
    -Djarsigner.keypass=sus{lZIkq0wYx48HZrHdsUI4mc7z9RB9NdoafG8UgdFAgU8=} \
    -Djarsigner.tsa=http://timestamp.digicert.com

========== BUILD DONE ===m

# copy build result to osate-build.sei.cmu.edu

========== TEST ==========

# add git tag
cd $GIT_ROOT/osate2
git tag $NEW_VERSION_NO-RELEASE

# push
cd $GIT_ROOT/osate2
git push --set-upstream origin $NEW_VERSION_NO
git push --tags

#################################
# PREPARE MASTER FOR NEXT VERSION
#################################

# switch to master branch
cd $GIT_ROOT/osate2
git checkout master && git pull

# update product version
# in parent poms and product files
cd $GIT_ROOT/osate2
mvn org.eclipse.tycho:tycho-versions-plugin:set-version -Dartifacts=osate2.main-pom -DnewVersion=$NEXT_VERSION -Dproperties=osate.version

# CAUTION: Make sure that this didn't unintentionally increase a plugin or feature version. 
# for now: manually revert the change to the help plugin version

#################
# MANUAL STEP !!!
#
# set version in help and product plugin to 2.x.90-SNAPSHOT
# pom, manifest, product files
#################

# commit new version
cd $GIT_ROOT/osate2
git add .
git commit -m"Set OSATE version to $NEXT_VERSION"

# push
cd $GIT_ROOT/osate2
git push --follow-tags
```

# Then
 1. update API version in setup
 1. create new release for oomph version management
   - delete releng/version-management/ release.digest and release.xml
