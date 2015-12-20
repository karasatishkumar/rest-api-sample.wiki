## Fork Repository

Forking a repository is a simple two-step process.

On GitHub, navigate to the [karasatishkumar/rest-api-sample](https://github.com/karasatishkumar/rest-api-sample ) repository.

1. Fork button In the top-right corner of the page, click Fork.
2. That's it! Now, you have a fork of the original karasatishkumar/rest-api-sample repository.

## Keep your fork synced

You might fork a project in order to propose changes to the upstream, or original, repository. In this case, it's good practice to regularly sync your fork with the upstream repository. To do this, you'll need to use Git on the command line. You can set the upstream repository using the same [karasatishkumar/rest-api-sample](https://github.com/karasatishkumar/rest-api-sample ) repository you just forked!

## Create a local clone of your fork

Right now, you have a fork of the [karasatishkumar/rest-api-sample](https://github.com/karasatishkumar/rest-api-sample ) repository, but you don't have the files in that repository on your computer. Let's create a clone of your fork locally on your computer.

1. On GitHub, navigate to your fork of the [karasatishkumar/rest-api-sample](https://github.com/karasatishkumar/rest-api-sample ) repository.
2. Clone URL button In the right sidebar of your fork's repository page, click  to copy the clone URL for your fork.
3. Open Terminal (for Mac and Linux users) or the command prompt (for Windows users).

4. Type `git clone`, and then paste the URL you copied in Step 2. It will look like this, with your GitHub username instead of `YOUR-USERNAME`:

```python
    $ git clone https://github.com/YOUR-USERNAME/rest-api-sample
```

5. Press Enter. Your local clone will be created.

````python
    git clone https://github.com/YOUR-USERNAME/rest-api-sample
    Cloning into `rest-api-sample`...
    remote: Counting objects: 10, done.
    remote: Compressing objects: 100% (8/8), done.
    remove: Total 10 (delta 1), reused 10 (delta 1)
    Unpacking objects: 100% (10/10), done.
```

Now, you have a local copy of your fork of the rest-api-sample repository!

## Configure Git to sync your fork with the original rest-api-sample repository

When you fork a project in order to propose changes to the original repository, you can configure Git to pull changes from the _original_, or _upstream_, repository into the local clone of your fork.

1. On GitHub, navigate to the [karasatishkumar/rest-api-sample](https://github.com/karasatishkumar/rest-api-sample ) repository.
2. In the right sidebar of the repository page, click  to copy the clone URL for the repository.
3. Open Terminal (for Mac and Linux users) or the command prompt (for Windows users).
4. Go to the root of your cloned repository.
5. Type `git remote -v` and press **Enter**. You'll see the current configured remote repository for your fork.

```python
    $ git remote -v
    origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
    origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
```

6. Type `git remote add upstream`, and then paste the URL you copied in Step 2 and press **Enter**. It will look like this:

```python
    $ git remote add upstream https://github.com/karasatishkumar/rest-api-sample
```

7. To verify the new upstream repository you've specified for your fork, type `git remote -v` again. You should see the URL for your fork as origin, and the URL for the original repository as `upstream`.

```python
    $git remote -v
    origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
    origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
    upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)
    upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (push)
```

Now, you can keep your fork synced with the upstream repository with a few Git commands. For more information, see "[Syncing a fork](https://help.github.com/articles/syncing-a-fork/)"