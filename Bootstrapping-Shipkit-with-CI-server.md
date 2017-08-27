# Work in progress!

Learn how to use Shipkit with CI server.

Although Shipkit can work with any CI server we will use Travis CI because it integrates out of the box.
In previous exercise (Shipkit test drive) we performed the release from local machine.
Releasing from local is no good for fully automated releases and proper continuous delivery.
Let's put CI server in action!

## 1. Sign up for Travis CI

It's free and super fast, you will sign up with your GitHub account:

***

## 2. Enable CI for your repo

Now, let's enable Travis CI for your fork of 'shipkit-bootstrap' (fork was created in test drive exercise)
Navigate to your profile page in Travis CI:

Enable your 'shipkit-bootstrap' repository in Travis CI:

***

## 3. Run a build, expect failure

To trigger build, just push any change to the repo.
The build will fail because Travis CI build does not have permissions to push to your repo.
In order to perform the release, we need to push new tag, version bump and release notes to the repo.

***

## 4. Use GitHub Auth Token

Let's get GitHub personal auth token set up with Travis CI!
Please follow great documentation on GitHub [how to obtain the token](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/).
Hint: use 'repo' OAuth scope.

When you have the token, go to Travis CI settings for 'xxx/shipkit-bootstrap' repository.


