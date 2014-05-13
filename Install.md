# install mongodb 

```
brew update
brew install mongodb
```

# clone sources

```
git clone git@github.com:html5j/5jcup-site.git
cd html5j
bundle install --path=vendor/bundle
```

# start mongodb

`bundle exec mongod --dbpath=db/mongo`

# start locomotive

`bundle exec rails server`

# access locomotivecms

`open http://localhost:3000/locomotive`
-> Create admin user through the browser

# set apikeys

```
gem install locomotivecms_wagon
bundle exec wagon init html5j-content
cd html5j-content
```
edit config/deploy.yml

```deploy.yml
development:
  host: localhost:8080
  api_key: {YOUR_API_KEY_OBTAINED_FROM_LOCAL_SERVER}
staging:
  host: html5jcup.herokuapp.com
  api_key: {YOUR_API_KEY_OBTAINED_FROM_STAGING_SERVER}
production:
  host: 5jcup.org
  api_key: {YOUR_API_KEY_OBTAINED_FROM_PRODUCTION_SERVER}
  ssl: true
```

# pull data from production
below commands will pull data of page templates and data entries (excludes files)
```
bundle exec wagon pull production -r pages content_entries
```

# push data to server
below commands will push data of page templates and data entries (excludes files)
```
bundle exec wagon push development -r pages content_entries # for development
bundle exec wagon push staging -r pages content_entries # for staging
bundle exec wagon push production -r pages content_entries # for production
```