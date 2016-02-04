
Add _gem 'rails_12factor'_ to the Gemfile.

    git clone https://github.com/NCAR/chords_portal.git
    cd chords_portal
    git checkout hero
    bundle install
    git add Gemfile.lock
    git commit -m"Added rails_12factor"
    heroku config:add RACK_ENV=development RAILS_ENV=development
    heroku config:add BUILDPACK_URL=https://github.com/joelcogen/heroku-buildpack-rails-unicorn-nginx
    git push heroku hero:master
    heroku run rake db:migrate
    heroku run rake db:seed
    heroku open


