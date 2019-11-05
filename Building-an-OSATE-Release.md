**Needs to be updated**

Update additional repositories to correct versions!

ocarina parent pom needs to be updated manually
```bash
NEW_VERSION_NO=2.6.0
NEW_VERSION=$NEW_VERSION_NO.vfinal
NEXT_VERSION=2.6.1-SNAPSHOT

GIT_ROOT=$HOME/git/osate_$NEW_VERSION_NO-build
DEVELOP_REPOS=""
MASTER_REPOS="osate2 osate2-ocarina"
ALL_REPOS="$DEVELOP_REPOS $MASTER_REPOS"

mkdir -p $GIT_ROOT
cd $GIT_ROOT

# clone repos
git clone git@github.com:osate/osate2
git clone git@github.com:OpenAADL/osate2-ocarina

# switch to master branches
for repo in $ALL_REPOS; do echo $repo; (cd $repo && git checkout master && git pull); done

# create release branches and check out
for repo in $ALL_REPOS; do 
    echo $repo;
    (cd $repo; git checkout -b $NEW_VERSION_NO); 
done
 
# update OSATE version
cd $GIT_ROOT/osate2
mvn org.eclipse.tycho:tycho-versions-plugin:set-version -Dartifacts=osate2 -Dtycho.mode=maven -DnewVersion=$NEW_VERSION

# update ocarina version
cd $GIT_ROOT/osate2-ocarina
mvn org.eclipse.tycho:tycho-versions-plugin:set-version -Dtycho.mode=maven -DnewVersion=$NEW_VERSION

# set osate version maven property
# for some reason ${project.version} doesn't work
cd $GIT_ROOT/osate2/core/org.osate.build.main
sed -i "s/<osate.version>[^<]*<\/osate.version>/<osate.version>$NEW_VERSION<\/osate.version>/" pom.xml

# commit new version
cd $GIT_ROOT
for repo in $ALL_REPOS; do 
    echo $repo
    (cd $repo && git add . && git commit -m"Set OSATE version to $NEW_VERSION")
done

# new stable update site URL
cd $GIT_ROOT/osate2/core/org.osate.build.product
sed -i "s/osate\/testing\/updates/osate\/stable\/${NEW_VERSION_NO}\/updates/" osate.product

# and commit the change
git add osate.product
git commit -m"Set update site to new version"

# build for all platforms
# note: passwords are encrypted here
cd $GIT_ROOT/osate2
mvn clean verify -Pfull -U -Dtycho.localArtifacts=ignore -Djgit.dirtyWorkingTree=error \
    -Dsign=true -Djarsigner.keystore=file:///home/lw/.pki/codesign.pkcs12 \
    -Djarsigner.storepass=wis18{n824hiOUTfUHUZUWe0HAyDPG3P6ZoL4/FqdUvgnk+j8=} \
    -Djarsigner.keypass=sus{lZIkq0wYx48HZrHdsUI4mc7z9RB9NdoafG8UgdFAgU8=} \
    -Djarsigner.tsa=http://sha256timestamp.ws.symantec.com/sha256/timestamp

========== BUILD DONE ===

# copy build result to osate-build.sei.cmu.edu
TARGET_DIR=/var/www/html/download/osate/staging
ssh lwrage_mgr@jericho.sei.cmu.edu "mkdir -p $TARGET_DIR/products; mkdir -p $TARGET_DIR/updates"

cd $GIT_ROOT/osate2/core/org.osate.build.product/target/products
scp osate2-$NEW_VERSION_NO-vfinal-* lwrage_mgr@jericho.sei.cmu.edu:$TARGET_DIR/products/

cd $GIT_ROOT/osate2/core/org.osate.build.product/target/repository
scp -r * lwrage_mgr@jericho.sei.cmu.edu:$TARGET_DIR/updates

========== TEST ==========

# add git tag
cd $GIT_ROOT
TAG=$NEW_VERSION_NO-RELEASE
for repo in $ALL_REPOS; do echo $repo; (cd $repo && git tag $TAG); done

# push
cd $GIT_ROOT
for repo in $ALL_REPOS; do echo $repo; (cd $repo && git push --set-upstream origin $NEW_VERSION_NO && git push --tags); done

# switch to master branch
cd $GIT_ROOT
for repo in $ALL_REPOS; do echo $repo; (cd $repo && git checkout master && git pull); done

# update OSATE version
cd $GIT_ROOT/osate2
mvn org.eclipse.tycho:tycho-versions-plugin:set-version -Dartifacts=osate2 -Dtycho.mode=maven -DnewVersion=$NEXT_VERSION

# update ocarina version
cd $GIT_ROOT/osate2-ocarina
mvn org.eclipse.tycho:tycho-versions-plugin:set-version -Dtycho.mode=maven -DnewVersion=$NEXT_VERSION

# set new snapshot version
cd $GIT_ROOT/osate2/core/org.osate.build.main
sed -i "s/<osate.version>[^<]*<\/osate.version>/<osate.version>$NEXT_VERSION<\/osate.version>/" pom.xml

# commit new version
cd $GIT_ROOT
for repo in $ALL_REPOS; do 
	echo $repo
	(cd $repo && git add . && git commit -m"Set OSATE version to $NEXT_VERSION")
done

# new update site URL
cd $GIT_ROOT/osate2/core/org.osate.build.product
sed -i "s/\(osate\/\)stable\/$NEW_VERSION_NO/\1testing/" osate.product

# and commit the change
git add osate.product
git commit -m"Set update site to testing version"

# push
cd $GIT_ROOT
for repo in $ALL_REPOS; do echo $repo; (cd $repo && git push --follow-tags); done
```