# Forking Upshift Network

> Helpful hint: https://help.github.com/articles/fork-a-repo/

1. Fork the Upshift.Network repository
1. _Optional: Rename the forked repository according to your taste_
1. Clone the forked repository to your computer
1. Run `git remote add upstream git@github.com:UpshiftNetwork/upshift.network.git`, so that you can fetch the latest updates to Upshift Network by running `git fetch`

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
