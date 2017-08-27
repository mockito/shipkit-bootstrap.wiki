# Shipkit workflow test drive in 4 simple steps

## 1. Fork & clone

From GitHub Web UI fork this repo and clone it to your computer:

![Fork repository](https://github.com/mockito/shipkit-images/raw/master/bootstrap-guide/01-fork.png)

***

## 2. Dummy change

Check out new branch, make some dummy change, commit and push to remote repo.
If you are feeling lazy just copy & run below:

```
git checkout -b shipkit-testing
echo "Shipkit testing" >> README.md
git commit README.md -m "Shipkit testing"
git push --set-upstream origin shipkit-testing
```

***

## 3. Pull request

In GitHub, open PR with the dummy change pushed in the previous step:

![New pull request](https://github.com/mockito/shipkit-images/raw/master/bootstrap-guide/05-new-pull-request.png)

**Important**: set the "base fork" to your own fork because this way you can merge it immediately:

![](https://github.com/mockito/shipkit-images/raw/master/bootstrap-guide/06-open-pull-request.png)

Merge it right away:

![](https://github.com/mockito/shipkit-images/raw/master/bootstrap-guide/08-merge.png)

***

## 4. Ship it

Perform release on the master branch. 
Pull from the repo to get the dummy change merged in the previous step.
Then ship it!

Feeling lazy? Just copy below to the terminal and run!

```
git checkout master
git pull
./gradlew performRelease
```

***

## Congratulations!

You shipped with Shipkit.
See the build output for more information what exactly happened.