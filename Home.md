
[ruby@test_develop ~]$ systemctl status passenger
● passenger.service - Passenger Standalone Application Server
   Loaded: loaded (/usr/lib/systemd/system/passenger.service; enabled; vendor preset: disabled)
   Active: active (running) since Thu 2023-08-24 13:25:04 KST; 34min ago
  Process: 70862 ExecStop=/usr/local/rvm/gems/ruby-2.6.5/gems/passenger-6.0.12/bin/passenger stop --pid-file /home/ruby/ruby_develop_test/tmp/pids/passenger.80.pid (code=exited, status=0/SUCCESS)
  Process: 70884 ExecStart=/usr/local/rvm/gems/ruby-2.6.5/gems/passenger-6.0.12/bin/passenger start --daemonize --instance-registry-dir /tmp --environment development --nginx-config-template /home/ruby/ruby_develop_test/nginx.conf.erb (code=exited, status=0/SUCCESS)
   CGroup: /system.slice/passenger.service
           ├─70890 Passenger watchdog
           ├─70894 Passenger core
           ├─70904 nginx: master process /usr/local/rvm/gems/ruby-2.6.5/gems/passenger-6.0.12/buildout/support-binaries/nginx-1.20...
           ├─70907 nginx: worker process
           ├─70918 /usr/local/rvm/gems/ruby-2.6.5/gems/passenger-6.0.12/buildout/support-binaries/PassengerAgent temp-dir-toucher ...
           ├─71874 Passenger RubyApp: /home/ruby/ruby_develop_test (development)
           ├─74427 Passenger RubyApp: /home/ruby/ruby_develop_test (development)
           ├─74464 Passenger RubyApp: /home/ruby/ruby_develop_test (development)
           ├─74500 Passenger RubyApp: /home/ruby/ruby_develop_test (development)
           ├─74706 Passenger RubyApp: /home/ruby/ruby_develop_test (development)
           ├─75416 Passenger AppPreloader: /home/ruby/ruby_develop_test
           └─75475 Passenger RubyApp: /home/ruby/ruby_develop_test (development)