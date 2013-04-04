## Prerequirements

Development should in any case be bound to exactly one issue. If it is not possible to devide the implementation of two issues, please check if it makes sense to make one issues out them. If nothing other helps it is allowed to combine more than one issue in one Development cycle, but it is not nice. You should never implement anything out of an issue. If you need to implement something without an issue, than create an issue.

In this Text we will assume that we want to implemnt Issue N the short description M. M may not be more than one line and should not be more than a few characters, as we use at name of a branch, together with N.

I assume that you have a branch dedupv1_next, which is bound to next in the centralized repository dedupv1 at github. If this repository has another name, than you have to change it in the following commands. I also assume that the repository dedupv1 is reachable under the name dedupv1 and that your repository on github is reachable under the name origin.

## Creating a new Branch

At first you need an up-to-date version of dedupv1-next:

```sh
git checkout dedupv1_next
git fetch dedupv1
git merge dedupv1/next
```

If there are merge errors in this step, you have a problem: There should be no changes on your side if you are following this development cycle. If necessary you can delete your branch and create a new copy of dedupv1-next:

```sh
git reset --hard HEAD # remove any changes of the commit
git checkout master # You need to change into another branch
git branch -D dedupv1_next
git branch dedupv1_next dedupv1/next
git checkout dedupv1_next
```

If you have a an up-to-date version of dedupv1-next you need to create a new branch. Therefore you first need a name of tha branch. The name of the Branch is taken by the following template:

`issue_N_M`

As described before N is the number of the issue and M is short description. Any spaces in M are replaced by underscores. If the branch has to cover more than one issue, than mark it with one of the issue numbers and remark in the issue that it is bound to other issues (with their numbers). If you e.g. want to implement issue 123 which adds the new feature to delete everything than the branch would be named as `issue_123_add_delete_everything`. From now on I call the the name of the branch BRANCH_NAME. Beeing in the up-to-date dedupv1-next branch we create the new branch:

```sh
git branch BRANCH_NAME
git checkout BRANCH_NAME
git push origin BRANCH_NAME
```

## Creating Tests

For bigger Issues you might want to run the tests on james also on your branch. To do so, log in as root on james and go to the directory `admin_jenkins`. There you have to open add_build_branch.sh in an editor. There you have to change the Variables `BRANCH`, `REPOSITORY`, `OWNER_EMAIL` and `SHORTNAME` to fit to your branch. Here is an example of the script:

```
#!/bin/bash

BRANCH="issue_260_faster_log_replay"
# One of the following:
# * git@github.com:dedupv1/dedupv1.git
# * git@github.com:dmeister/dedupv1.git
# * git@github.com:fermat2a/dedupv1.git
# * git@github.com:gbi/dedupv1.git
REPOSITORY="git@github.com:fermat2a\/dedupv1.git"
EMAIL="John-Smith@example.org"
SHORTNAME="fermat2a-i260"

TEMPLATE_PATH="/var/lib/jenkins/jobs"
TMP_DIR="/root/tmp"
JENKINS_JAR="/root/admin_jenkins/jenkins-cli.jar"

pwd=`pwd`

mkdir -p $TMP_DIR
cp -r ${TEMPLATE_PATH}/template-* ${TMP_DIR}/

cd $TMP_DIR
for SCR_NAME in template-*
do #echo $SCR_NAME
   BASE_PROJECT_NAME=`echo $SCR_NAME | cut -b 10- -`
   #echo $BASE_PROJECT_NAME
   TARGET_NAME=${SHORTNAME}-${BASE_PROJECT_NAME}
   mkdir $TARGET_NAME
   cp -r $SCR_NAME/* $TARGET_NAME/
   cd $TARGET_NAME
   sed -i "s/template-dedupv1/${SHORTNAME}-dedupv1/g" config.xml
   sed -i "s/REPOSITORY_URL/${REPOSITORY}/g" config.xml
   sed -i "s/BRANCH_NAME/${BRANCH}/g" config.xml
   sed -i "s/OWNER_EMAIL/${OWNER_EMAIL}/g" config.xml
   cat config.xml | java -jar $JENKINS_JAR -s http://james:8080/ create-job $TARGET_NAME
   # The following would update an existing job:
   # cat config.xml | java -jar $JENKINS_JAR -s http://james:8080/ update-job $TARGET_NAME
   cd ..
done

cd $pwd
```

After you changed the script, just execute it, and the jobs will be created. Next you sould create a new view on james consisting all Projects beginning with the given `SHORTNAME`.

If for any reason the jenkins-cli.jar is missing <ou can get it at http://james:8080/cli. Other ways to access it are described at http://james:8080/api/

## Development and Reviews

Using the new branch you can start to implement. You can commit as often as you need, as long as you are only do local commits or commits to your repository. While developing do not forget to implement or update unit tests and system tests. When you think everything works, so it compiles and the tests for your code work as expacted, commit your work and push it to your repository. Then you need to create a request for a review. Therefore at first you have to find out how much commits you have done in the branch. You can see the commits by using `git log`. If you have C commits then you can create the review by typing:

```sh
git push
# Post Review does not work at the moment
# post-review --revision-range=HEAD~C
# Instead we create a diff
git diff --full-index HEAD~C > ~/diff.file
```

Because `post-review` does not work at the moment you have to upload the created `diff.file` by hand. Therefore got to [review](http://review.lab) (that is the name of our reviewboard server), create a new request. There you can upload the file.

If `post-review` works: A browser window should pop up where you can change the request. Have a look at the title, the message and the tests done and update the text. You also should update the recievers of the request. Then publish the request and wait for reviews. 

If you need to change your implementation as a result of the reviews, you can do it as before. After this you need to update the review request. I assume that the Request has the ID R and C is again the number of commits for the whole branch (so it has increased now!). Then you can update the review by calling:

```sh
git push
post-review -r R --revision-range=HEAD~C
# Again you will have to generate the diff by hand now, but I did not try it until now.
```

You need to do this again until your code is o.k. has got a ship it by your reviewers.

## Merging your code with next

After you implementation is reviewed ou may want to put it in dedupv1/next, so it will be part of the upcoming main version. To do this you first have to to rebase your branch, so it is only one commit. We do not want to keep the single commits in the branch to be part of the main repository as it would end up in an unmaintainable history. Tor rebase you need to know the number of commits again. Let C be the number of commits plus 1 (just to see the last commit you want to keep), then call:

```sh
git rebase -i HEAD~C
```

Now your editor opens with a windows that could like the following (This is also described on [this page](http://blog.madism.org/index.php/2007/09/09/138-git-awsome-ness-git-rebase-interactive)):

```
pick cefa019 [#288] Did something before branch
pick dee3f6e First commit of the branch
pick 1a61f5f Second commit of the branch
pick e34ff23 Third commit of the branch

# Rebase 2988a24..fa61f5f onto 2988a24
#
# Commands:
#  p, pick = use commit
#  r, reword = use commit, but edit the commit message
#  e, edit = use commit, but stop for amending
#  s, squash = use commit, but meld into previous commit
#  f, fixup = like "squash", but discard this commit's log message
#
# If you remove a line here THAT COMMIT WILL BE LOST.
# However, if you remove everything, the rebase will be aborted.
#
```

You need to edit first commit of the branch (to change the commit message) and to squash the second and third commit. So change the file to the following in this example:

```
pick cefa019 [#288] Did something before branch
r dee3f6e First commit of the branch
s 1a61f5f Second commit of the branch
s e34ff23 Third commit of the branch

# Rebase 2988a24..fa61f5f onto 2988a24
#
# Commands:
#  p, pick = use commit
#  r, reword = use commit, but edit the commit message
#  e, edit = use commit, but stop for amending
#  s, squash = use commit, but meld into previous commit
#  f, fixup = like "squash", but discard this commit's log message
#
# If you remove a line here THAT COMMIT WILL BE LOST.
# However, if you remove everything, the rebase will be aborted.
#
```

Than save the file and exit the editor. Next you can change the message of the first commit and you can see how the other commits are melted in it. The message of the first commit should get a fixed first line. Having N as the ID of the issue solved by the branch and M the short description the first line of the commit message should be as followed:

`[#N] M`

After you build you build the commit you need to bring it into dedupv1-next. Therefore you have to remember the commit ID, as we want to cherry-pick it later. I assume the ID is CID. If you do no more know it, just call `git log'.

Now we change into dedupv1-next and bring it up-to-date:

```sh
git checkout dedupv1_next
git fetch dedupv1
git merge dedupv1/next
```

Again there should be no merge conflicts, as there may be no changes if you are following this development cycle. So you can cherry pick the commit containing your implementation:

```sh
git cherry-pick CID
```

Now it may be possible that there are conflicts. Please repair them and commit. Then you can update dedupv1/next:

```sh
git push dedupv1 dedupv1_next:next
```

Now you are allowed to delete the branch. Please also delete the branch in your repository at github.

```sh
git branch -D BRANCH_NAME
git push origin :BRANCH_NAME
```
