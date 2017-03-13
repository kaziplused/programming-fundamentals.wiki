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