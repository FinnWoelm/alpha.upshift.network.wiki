# Forking Upshift Network

> Helpful hint: https://help.github.com/articles/fork-a-repo/

**Using Github:**

1. Fork the Upshift.Network repository by clicking the fork button 
1. _Optional: Rename the forked repository according to your taste_
1. Clone the forked repository to your computer
1. Add the upstream remote:  
`git remote add upstream git@github.com:UpshiftNetwork/upshift.network.git`
1. Track only the master branch:  
`git remote set-branches upstream master`

**Using Git:** (necessary when you already have a forked copy in a repo)

1. Set up a new Git repository (eg: git@github.com:me/my-new-repo)
1. Fork the Upshift.Network repository by running  
`git clone git@github.com:UpshiftNetwork/upshift.network`
1. _Optional: Rename the forked repository according to your taste:  
`mv upshift.network new_name`_
1. Enter the new directory `cd upshift.network` (or whatever the new_name is)
1. _Optional: Get rid of existing tags:  
`git tag | xargs git tag -d`_
1. _Optional: Create a development branch:  
`git checkout -b development`_
1. Set the remote URL to your new repository:  
`git remote set-url origin git@github.com:me/my-new-repo.git`
1. Push your repository:  
`git push --all origin`
1. Add the upstream remote:  
`git remote add upstream git@github.com:UpshiftNetwork/upshift.network.git`
1. Track only the master branch:  
`git remote set-branches upstream master`

# Setting Up Upshift Network

1. Set up environment variables in `config/application.yml`
1. Set the appropriate settings in `config/database.yml`
1. Run `rake db:setup`
1. _Optional: Modify readme according to your needs_
1. _Optional: [Set up Travis CI testing](https://travis-ci.org/)_
  1. Modify the following lines in `.travis.yml` with the name of your test database:

    ~~~
    before_script:
      - psql -c 'create database name_of_your_test_database;' -U postgres
    ~~~
1. _Optional: [Set up a version badge](https://badge.fury.io/for/gh/)_
1. _Optional: Set up `.rspec` according to your needs_

  ~~~
  --color
  --require spec_helper
  --format documentation
  ~~~
1. _Optional: Set up branch protection for `master` and `development`_

# Deploying Upshift Network


# Fetching Updates

1. Run `git fetch --no-tags` to get the latest changes from Upshift Network
1. Merge latest changes into development:

  ~~~
  git checkout development
  git merge --no-ff upstream/master
  ~~~