# GIT CHECKOUT
git clone https://github.com/badong2210/jspringbot-mvn-repo.git
git clone https://github.com/alvinrdeleon/quizler.git

# GIT MAVEN DEPLOY
1. Make sure github/jspringbot-libraries and github/jspringbot-mvn-repo are updated and all files are committed
	git pull
	git status

2. Once jspringbot-libraries is updated execute this command
	mvn -DaltDeploymentRepository=snapshot-repo::default::file:../jspringbot-mvn-repo/snapshots clean deploy

3. Go to github/jspringbot-mvn-repo
	git pull	- to update
	git add .
	git commit -m "Updated Snapshots"
	git push origin master

# JSPRINGBOT PAGES BRANCH (How to checkout)

1. git clone https://github.com/jspringbot/jspringbot.git jspringbot-pages
2. cd jspringbot-pages/
3. git checkout origin/gh-pages -b gh-pages
4. git branch -d master
5. git branch

# TO ADD FILES
git push origin master
Username for 'https://github.com': badong2210
Password for 'https://badong2210@github.com': 7y
Delta compression using up to 2 threads.
Compressing objects: 100% (14/14), done.
Writing objects: 100% (17/17), 3.99 KiB, done.
Total 17 (delta 2), reused 0 (delta 0)
To https://github.com/badong2210/jspringbot-samples.git
 * [new branch]      master -> master

# TO DELETE
git rm -r jspringbot-sample-selenium/
git commit -m "remove jspringbot-sample-selenium"
push using github "sync"

# RELEASES START
## RELEASE COMMANDS
1. mvn release:clean
2. mvn release:prepare
3. mvn release:perform

## OSS SETUP
1. Login to https://oss.sonatype.org/
2. Close (put comment of the release version)
3. Wait for close confirmation email
4. Release (put comment of the release version)
5. Done

## RELEASE SEQUENCE
1. jspringbot
2. jspringbot-maven-plugin (update jspringbot to latest release version)
3. jspringbot-libraries (update jspringbot to latest release version)
4. jsprintbot-base (update jspringbot and libraries to latest release version)

# TO TAG FILES
commit pom with version 1.1
git tag 1.1
git push origin --tags

# TO DELETE WRONG TAGS
git push --delete origin 1.1

# TO GENERATE LIBRARY DOCUMENTATION FROM JSPRINGBOT LIBRARIES
1. cd jspringbot-libraries
2. mvn compile jspringbot:libdoc
3. copy the generated html file to jspringbot-pages
4. commit and push

# TO GENERATE LIBRARY DOCUMENTATION FROM JSPRINGBOT
1. cd jspringbot-libraries
2. mvn compile jspringbot:libdoc
3. copy the generated html file to jspringbot-pages
4. commit and push