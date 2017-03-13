## Raising PR (Gotcha)
Make sure when you are raising a PR (pull request), you choose your own `master` branch as the _base_, and not `kaziplused:master`. See illustration below:

<img width="1045" alt="screen shot 2017-03-13 at 11 46 19 am" src="https://cloud.githubusercontent.com/assets/261265/23847370/110434ba-07e3-11e7-9446-d8334c065c82.png">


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
