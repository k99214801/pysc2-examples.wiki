[ruby@rail4 ~]$ systemctl status passenger
● passenger.service - Passenger Standalone Application Server
   Loaded: loaded (/usr/lib/systemd/system/passenger.service; enabled; vendor preset: disabled)
   Active: active (running) since Mon 2023-08-21 18:12:07 KST; 2 days ago
  Process: 144796 ExecStop=/usr/local/rvm/gems/ruby-2.6.5/gems/passenger-6.0.12/bin/passenger stop --pid-file /home/ruby/travelwallet_server/passenger.80.pid (code=exited, status=0/SUCCESS)
  Process: 144821 ExecStart=/usr/local/rvm/gems/ruby-2.6.5/gems/passenger-6.0.12/bin/passenger start --daemonize --instance-registry-dir /tmp --environment production --nginx-config-template /home/ruby/travelwallet_server/nginx.conf.erb (code=exited, status=0/SUCCESS)
   CGroup: /system.slice/passenger.service
           ├─144827 Passenger watchdog
           ├─144830 Passenger core
           ├─144857 nginx: master process /usr/local/rvm/gems/ruby-2.6.5/gems/passenger-6.0.12/build...
           ├─144858 nginx: worker process
           ├─144861 nginx: worker process
           ├─144862 nginx: worker process
           ├─144863 nginx: worker process
           ├─144864 nginx: worker process
           ├─144865 nginx: worker process
           ├─144866 nginx: worker process
           ├─144867 nginx: worker process
           ├─144871 /usr/local/rvm/gems/ruby-2.6.5/gems/passenger-6.0.12/buildout/support-binaries/P...
           ├─144960 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145004 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145124 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145234 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145371 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145481 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145542 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145561 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145581 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145600 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145628 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145647 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145666 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145686 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145715 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145734 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145753 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145773 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145794 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145813 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145833 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145853 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145872 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145899 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145926 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145951 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─145974 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─146012 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─146041 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─146062 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           ├─146081 Passenger RubyApp: /home/ruby/travelwallet_server (production)
           └─146101 Passenger RubyApp: /home/ruby/travelwallet_server (production)