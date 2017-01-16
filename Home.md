# Welcome to the Trac2Redmine wiki!

The current installation instructions here -> [RedmineInstall](http://www.redmine.org/projects/redmine/wiki/RedmineInstall) don't quite work for a fresh install on windows machines. 

You will hit all sorts of time consuming error messages.

So below is the installation procedure that works for Windows!

[Install Git](http://git-scm.com/download/win) - make sure you choose the option to add Git to Path

[Install Ruby 1.9.3](https://dl.bintray.com/oneclick/rubyinstaller/rubyinstaller-2.0.0-p648-x64.exe) - make sure you choose the option to add Ruby to Path

(It is confirmed that Ruby 2.2.6 is also works)

You next need to get an historic version of Ruby Gems installed (v2.3.0) 

The latest version of Ruby Gems at the time of writing is version 2.4.7 which [doesn't work on windows.](https://github.com/rubygems/rubygems/issues/977)

### So you need to do this:

Install the latest version of [RubyGems](https://rubygems.org/pages/download)

download it from the link above and extract it to a permanent location.

open a command prompt, `cd` to that directory

type `ruby setup.rb` and hit enter.

Downgrade the version of RubyGems to version 2.3.0.

open a command prompt

type `gem update --system 2.3.0` and hit enter.

You next need to install the Ruby Build tools

Download DevKit from [here](https://dl.bintray.com/oneclick/rubyinstaller/DevKit-mingw64-64-4.7.2-20130224-1432-sfx.exe)

[Instructions](https://github.com/oneclick/rubyinstaller/wiki/Development-Kit#devkit-overview)

Extract it to somewhere permanant

open a command prompt

cd to that directory

type `ruby dk.rb init` and hit enter

type `ruby dk.rb install` and hit enter

After you configure your MySQL Server, in this case, I prefer MySQL 5.5,

we can proceed our Redmine Installation;

### STEP 1;

* Edit your config/database.yml file accordingly,
* Edit your Gemfile, change source `https` to `http`

### STEP 2;

* Prepare your MySQL database,

You can now start with setting up Redmine, from the command prompt:

### STEP 3;

* `gem install bundler`
* add missing gems locally -> mimemagic, mysql2, rbpdf, nokogiri.
* add your Gemfile `gem "sqlite3"`
* add your Gemfile: 
`gem "activerecord-deprecated_finders", require: "active_record/deprecated_finders"`

### STEP 4;

* `bundle install`
* `bundle exec rake generate_secret_token`
* `set RAILS_ENV=production`
* `bundle exec rake db:migrate`
* `set RAILS_ENV=production`
* `set REDMINE_LANG=en`
* `bundle exec rake redmine:load_default_data`
* `bundle exec rails server webrick -e production` -> THIS IS FOR LOCALHOST TEST FOR OUR SETUP

### STEP 5; ADDITIONAL START COMMAND FOR ONLINE REDMINE SERVER

* `bundle exec rails server webrick -e production -b 192.168.***.*** -p 3000` -> ***.*** fill your Network IP

# Migration from Trac to Redmine

This is our guide for migration process: [RedmineMigrate](http://www.redmine.org/projects/redmine/wiki/RedmineMigrate) 

* Since we edit our Gemfile to add `gem "sqlite3"`, there must no need for locally installing sqlite, but if there is error, of course we can solve it by installing manually from local. `gem install sqlite3-1.3.12-x64-mingw32.gem`
* `gem install sqlite3-ruby`
* `rake redmine:migrate_from_trac RAILS_ENV="test"` -> or in our case, we can use "production" instead of "test"
* Fill the necessary information needed as:

`Trac directory []: /var/trac/myproject`

`Trac database adapter (sqlite, sqlite3, mysql, postgresql) [sqlite]:`

`Database encoding [UTF-8]:`

`Target project identifier []: myproject`

* The expected result:

`Migrating components..............................`

`Migrating milestones..............`

`Migrating custom fields.......`

`Migrating tickets.................................`

`Migrating wiki...........`

`Components: 29/30`

`Milestones: 14/14`

`Tickets: 1275/1275`

`Ticket files: 106/106`

`Custom values: 4409/4409`

`Wiki edits: 102/102`

### Some real result content:
![Redmine3.1.1](http://i.imgur.com/lQ8nwCW.png)
![Redmine3.3.1](http://i.imgur.com/4FD0yE7.png)

# ISSUES

* [Unable to start MySQL server](http://stackoverflow.com/questions/20166952/unable-to-start-mysql-server)
* [How to get a list of MySQL user accounts](http://stackoverflow.com/questions/1135245/how-to-get-a-list-of-mysql-user-accounts)
* [MANUAL Ruby on Rails - Installation -> not preferred](https://www.tutorialspoint.com/ruby-on-rails/rails-installation.htm)
* [Can't access RubyGems - possibly due to SSL?](http://stackoverflow.com/questions/27364008/cant-access-rubygems-possibly-due-to-ssl)
* [The SSL_connect returned=1 errno=0 state=SSLv3 read server certificate-Error on Ruby for Windows](https://gist.github.com/eyecatchup/20a494dff3094059d71d)
* [migrate_from_trac.rake dont work -> eLvErDe SOLUTION](http://www.redmine.org/issues/20943)
* [Alternative Guide for Trac2Redmine](http://stackoverflow.com/questions/37924919/migrating-from-trac-to-redmine-trac2redmine)

# PLUGINS [*](http://www.redmine.org/projects/redmine/wiki/Plugins)

* https://github.com/planio-gmbh/redmine-dmsf
* https://github.com/planio-gmbh/redmine_people
* https://github.com/planio-gmbh/clipboard_image_paste
* https://github.com/planio-gmbh/redmine-slack
* https://github.com/planio-gmbh/redmine_mentions
* https://github.com/planio-gmbh/redmine_default_custom_query
* https://github.com/giddie/redmine_default_assign
* https://github.com/two-pack/redmine_xls_export
* https://github.com/planio-gmbh/redmine_wiki_extensions
* https://github.com/planio-gmbh/redmine_issue_field_visibility
* https://github.com/planio-gmbh/redmine_code_review
* https://github.com/planio-gmbh/redmine_rate
* 
* 
* 
* https://lab.ozguryazilim.com.tr/redmine_plugins/redmine_mail_shaper/tree/master
* https://lab.ozguryazilim.com.tr/redmine_plugins/redmine_default_assignee/tree/master
* https://lab.ozguryazilim.com.tr/redmine_plugins/redmine_file_bucket
* https://lab.ozguryazilim.com.tr/redmine_plugins/redmine_timewatch

[Plan.io Source](http://plan.io/blog/post/142349004143/redmine-plugins-the-top-9-planio-approved-plugins)

[OzgurYazilim Source](https://lab.ozguryazilim.com.tr/redmine_plugins/)

### IMPORTANT NOTE FOR PLUGIN INSTALLATION
* I had to edit most of the Gemfiles of the plugins (source 'https://rubygems.org' -> source '**http**://rubygems.org')
* Also had to change the git sources to rubygems (git: 'https://github.com/***/***.git' -> source 'http://rubygems.org')