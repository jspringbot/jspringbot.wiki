# GIT CHECKOUT
```
git clone https://github.com/badong2210/jspringbot-mvn-repo.git
git clone https://github.com/jspringbot/jspringbot.git
```

# GIT MAVEN DEPLOY
Make sure github/jspringbot-libraries and github/jspringbot-mvn-repo are updated and all files are committed
```
git pull
git status
```
Once jspringbot-libraries is updated execute this command
```
mvn -DaltDeploymentRepository=snapshot-repo::default::file:../jspringbot-mvn-repo/snapshots clean deploy
```
Go to github/jspringbot-mvn-repo 
```
git pull	- to update
git add .
git commit -m "Updated Snapshots"
git push origin master
```

# PAGES BRANCH (How to checkout)
```
git clone https://github.com/jspringbot/jspringbot.git jspringbot-pages
cd jspringbot-pages/
git checkout origin/gh-pages -b gh-pages
git branch -d master
git branch
```

# TO ADD FILES
```
git push origin master
Username for 'https://github.com': badong2210
Password for 'https://badong2210@github.com': **
Delta compression using up to 2 threads.
Compressing objects: 100% (14/14), done.
Writing objects: 100% (17/17), 3.99 KiB, done.
Total 17 (delta 2), reused 0 (delta 0)
To https://github.com/badong2210/jspringbot-samples.git
 * [new branch]      master -> master
```

# TO DELETE
```
git rm -r jspringbot-sample-selenium/
git commit -m "remove jspringbot-sample-selenium"
git push origin
```

# RELEASES
## RELEASE COMMANDS
```
mvn release:clean
mvn release:prepare -Darguments="-DskipTests"
mvn release:perform -Darguments="-DskipTests"
```
## OSS SETUP
1. Login to https://oss.sonatype.org/
2. Close (put comment of the release version)
3. Wait for close confirmation email
4. Release (put comment of the release version)
5. Done

## RELEASE SEQUENCE
1. `jspringbot`
2. `jspringbot-maven-plugin` (update jspringbot to latest release version and commit)
3. `jspringbot-libraries` (update jspringbot and maven plugin to latest release version and commit)
4. `jsprintbot-base` (update jspringbot, maven plugin and libraries to latest release version and commit)

# TO TAG FILES
```
commit pom with version 1.1
git tag 1.1
git push origin --tags
```

# TO DELETE WRONG TAGS
```
git push --delete origin 1.1
```

# GENERATE LIB DOCUMENTATION
```
cd jspringbot-libraries
mvn compile jspringbot:libdoc
copy the generated html file to jspringbot-pages
commit and push
```