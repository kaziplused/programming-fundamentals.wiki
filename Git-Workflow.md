## Raising PR (Gotcha)
Make sure when you are raising a PR (pull request), you choose your own `master` branch as the _base_, and not `kaziplused:master`. See illustration below:

<img width="1022" alt="screen shot 2017-03-06 at 2 06 58 am" src="https://cloud.githubusercontent.com/assets/261265/23847322/e81588e2-07e2-11e7-8475-4960d4f48075.png">


## How to Keep your _fork_ up-to-date

Create another **remote** (call it `kp`, short for kaziplus) that points to the original _repo_, i.e.
```
$ git remote add kp https://github.com/kaziplused/programming-fundamentals.git
```

Once you've done that, you can now pull the updates in the remote branch on to your `master` branch, i.e.

```
$ git checkout master
$ git pull kp master
```
