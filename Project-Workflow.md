[pivotal]: https://www.pivotaltracker.com/n/projects/1321640

### Start a new feature

When you're assigned a task on [Pivotal Tracker][pivotal], before you start writing code you must create a feature branch for the feature you're about to implement.

```shell
$ cd /path/to/project
$ git checkout -b name-of-your-feature
```

Once you complete your task, commit your work and push your branch to your own copy of the repository on GitHub.


### Prepare and Submit a Pull Request (PR)

##### 1. Preparation

Once you complete your task, make sure you have the latest changes from `upstream`. You should do the following from your feature branch.

```shell
$ git fetch upstream
$ git merge upstream/develop
```

Every time you pull from upstream you want to make sure all test are still green. This is just a precaution measure to identify and isolate problems that may have been caused from the merge at an early stage, then deal with them right away.

```shell
$ bundle exec rspec
$ bundle exec cucumber
```

If everything looks good, you can push to your repository on GitHub

```shell
$ git push origin 
```


##### 2. Submit a PR

Head over to you repository on GitHub then move to your feature branch. 
Your should see a green button `Compare & pull-request`. Click it then on the new page make sure of the following:
- The `base fork` should be `AgileVentures/TakeMeAway` 
- `base: develop`
- `head fork: <your-github-username>/TakeMeAway`
- `compare: <your-feature-branch>`

Give your PR a title and add leave a comment explaining your changes. Members of the teams will then review your PR and merge it if there are no issues. In the event that you have to make some changes, commit them to your repository on the same branch. They will automatically be pushed to the PR too. You don't have to submit a new one.

If you encounter any problem or are unsure of something, contact team members on the slack channel. 
