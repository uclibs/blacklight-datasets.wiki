Make sure we are the apache user.  
1. double tunnel from libappstest using tmux:   
ssh sshap1prd01l.ad.uc.edu -L 7983:libschpsl1:8983   
ssh libschpwl1.private -L 1234:libschpsl1.private:8983  
1. cd /var/www/html/blacklight-datasets 
1. bundle install --path vendor/bundle 
1. bundle exec rails db:migrate 
1. bundle exec rails server -b 0.0.0.0 -d 
1. visit [https://libappstest.libraries.uc.edu](https://libappstest.libraries.uc.edu/blacklight-datasets):3000