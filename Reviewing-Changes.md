When there is a pending [pull request](https://github.com/swlegion/tts/pulls), you should try the changes locally before approving:
https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/checking-out-pull-requests-locally

Scroll to the bottom, and click on **command line instructions** to reveal something like this:
![Screenshot](https://user-images.githubusercontent.com/168174/71490478-dac8bb80-27df-11ea-8b21-ad17a1740c25.png)

For example, you can run:

```bash
git checkout -b nashjaee-fix-t21-models master
git pull https://github.com/nashjaee/tts.git fix-t21-models
```

This sets your local copy to the GitHub commit.

When you're done reviewing/trying out the changes simply run:

```bash
# Returns to the master branch. You can also checkout another branch, of course.
git checkout master
```

It is highly preferred to always test out changes before approving.