# Set up Ruby on rails running in Docker

guide

https://gorails.com/setup/ubuntu/16.04 

Error: https://github.com/rbenv/ruby-build/issues/594
sudo apt-get install autoconf bison build-essential libssl-dev libyaml-dev libreadline6 libreadline6-dev zlib1g zlib1g-dev 



restore database:
pscp development.sqlite3 docker@192.168.108.2:/home/docker/RubyECommercy/db/
