~ ab -n 100 -c 100 -p sms.json -T 'application/json' 'http://staging.travel-wallet.com/api/v4/verification_sms'
This is ApacheBench, Version 2.3 <$Revision: 1901567 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking staging.travel-wallet.com (be patient).....done


Server Software:
Server Hostname:        staging.travel-wallet.com
Server Port:            80

Document Path:          /api/v4/verification_sms
Document Length:        106 bytes

Concurrency Level:      100
Time taken for tests:   0.445 seconds
Complete requests:      100
Failed requests:        99
   (Connect: 0, Receive: 0, Length: 99, Exceptions: 0)
Non-2xx responses:      99
Total transferred:      27478 bytes
Total body sent:        38300
HTML transferred:       12877 bytes
Requests per second:    224.53 [#/sec] (mean)
Time per request:       445.368 [ms] (mean)
Time per request:       4.454 [ms] (mean, across all concurrent requests)
Transfer rate:          60.25 [Kbytes/sec] received
                        83.98 kb/s sent
                        144.23 kb/s total

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        4    6   1.4      6      10
Processing:    56   71  29.7     69     361
Waiting:       56   71  28.7     69     351
Total:         64   77  29.4     74     365

Percentage of the requests served within a certain time (ms)
  50%     74
  66%     77
  75%     78
  80%     78
  90%     80
  95%     81
  98%     85
  99%    365
 100%    365 (longest request)