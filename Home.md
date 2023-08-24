~ ab -n 100 -c 100 -p sms.json -T 'application/json' 'http://test-dev.travel-wallet.com/api/v4/verification_sms'
This is ApacheBench, Version 2.3 <$Revision: 1901567 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking test-dev.travel-wallet.com (be patient).....done


Server Software:
Server Hostname:        test-dev.travel-wallet.com
Server Port:            80

Document Path:          /api/v4/verification_sms
Document Length:        103 bytes

Concurrency Level:      100
Time taken for tests:   0.518 seconds
Complete requests:      100
Failed requests:        99
   (Connect: 0, Receive: 0, Length: 99, Exceptions: 0)
Non-2xx responses:      99
Total transferred:      27642 bytes
Total body sent:        38400
HTML transferred:       12874 bytes
Requests per second:    193.02 [#/sec] (mean)
Time per request:       518.079 [ms] (mean)
Time per request:       5.181 [ms] (mean, across all concurrent requests)
Transfer rate:          52.10 [Kbytes/sec] received
                        72.38 kb/s sent
                        124.49 kb/s total

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        4    8   2.3      8      12
Processing:    61   77  34.9     73     412
Waiting:       49   77  34.3     73     403
Total:         68   86  35.2     81     420

Percentage of the requests served within a certain time (ms)
  50%     81
  66%     86
  75%     94
  80%     96
  90%     98
  95%     98
  98%     99
  99%    420
 100%    420 (longest request)