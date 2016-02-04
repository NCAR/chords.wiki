Experimenting with heroku. 
* For some reason, it didn't seem to recognize mysql, so I created a branch named hero, which was copied from the
  _pg_ postgres branch. 
* Make sure that _gem 'rails_12factor'_ is in the Gemfile. If you have to add it, do a _bundle install_, 
  and then check Gemfile and Gemfile.lock into the repository.

    git clone https://github.com/NCAR/chords_portal.git
    cd chords_portal
    git checkout hero

Create the heroku app:

    heroku create chords-hero
    git push heroku hero:master
    heroku run rake db:migrate
    heroku run rake db:seed

Shortcut to open the web page:
    heroku open


