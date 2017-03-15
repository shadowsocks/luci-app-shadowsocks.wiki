FYI

  Method \ CPU         | DIR-505        | GL-iNet        | WNDR4300
 ----------------------|----------------|----------------|---------------
 rc4-md5               | 22.1 Mbits/sec | 14.9 Mbits/sec | 32.7 Mbits/sec 
 aes-128-cfb           | 12.0 Mbits/sec | 9.17 Mbits/sec | 20.2 Mbits/sec 
 aes-192-cfb           | 10.7 Mbits/sec | 8.49 Mbits/sec | 18.4 Mbits/sec 
 aes-256-cfb           | 9.74 Mbits/sec | 7.90 Mbits/sec | 15.9 Mbits/sec 
 aes-128-ctr           | 12.1 Mbits/sec | 9.10 Mbits/sec | 19.7 Mbits/sec 
 aes-192-ctr           | 10.9 Mbits/sec | 8.55 Mbits/sec | 18.9 Mbits/sec 
 aes-256-ctr           | 9.30 Mbits/sec | 8.02 Mbits/sec | 17.1 Mbits/sec 
 aes-128-gcm           | 6.90 Mbits/sec | 6.25 Mbits/sec | 11.4 Mbits/sec 
 aes-192-gcm           | 6.75 Mbits/sec | 5.88 Mbits/sec | 10.7 Mbits/sec 
 aes-256-gcm           | 5.64 Mbits/sec | 5.64 Mbits/sec | 10.3 Mbits/sec 
 camellia-128-cfb      | 8.42 Mbits/sec | 7.60 Mbits/sec | 13.7 Mbits/sec 
 camellia-192-cfb      | 7.82 Mbits/sec | 6.71 Mbits/sec | 11.5 Mbits/sec 
 camellia-256-cfb      | 7.19 Mbits/sec | 6.61 Mbits/sec | 10.8 Mbits/sec 
 bf-cfb                | 11.4 Mbits/sec | 9.00 Mbits/sec | 18.5 Mbits/sec 
 salsa20               | 16.3 Mbits/sec | 11.5 Mbits/sec | 23.8 Mbits/sec 
 chacha20              | 19.3 Mbits/sec | 12.4 Mbits/sec | 28.1 Mbits/sec 
 chacha20-ietf         | 19.6 Mbits/sec | 12.1 Mbits/sec | 27.9 Mbits/sec 
 chacha20-ietf-poly1305| 14.5 Mbits/sec | 12.7 Mbits/sec | 20.1 Mbits/sec 


  Method \ CPU         | i7-3720QM     | E5-2650 v2     | N3700
 ----------------------|---------------|----------------|---------------
 rc4-md5               | 587 Mbits/sec | 429 Mbits/sec  | 531 Mbits/sec
 aes-128-cfb           | 321 Mbits/sec | 544 Mbits/sec  | 506 Mbits/sec
 aes-192-cfb           | 296 Mbits/sec | 538 Mbits/sec  | 452 Mbits/sec
 aes-256-cfb           | 273 Mbits/sec | 460 Mbits/sec  | 447 Mbits/sec
 aes-128-ctr           | 313 Mbits/sec | 586 Mbits/sec  | 541 Mbits/sec
 aes-192-ctr           | 285 Mbits/sec | 574 Mbits/sec  | 537 Mbits/sec
 aes-256-ctr           | 266 Mbits/sec | 513 Mbits/sec  | 516 Mbits/sec
 aes-128-gcm           | 169 Mbits/sec | 233 Mbits/sec  | 323 Mbits/sec
 aes-192-gcm           | 161 Mbits/sec | 226 Mbits/sec  | 302 Mbits/sec
 aes-256-gcm           | 155 Mbits/sec | 220 Mbits/sec  | 263 Mbits/sec
 camellia-128-cfb      | 222 Mbits/sec | 128 Mbits/sec  | 227 Mbits/sec
 camellia-192-cfb      | 184 Mbits/sec | 93.4 Mbits/sec | 200 Mbits/sec
 camellia-256-cfb      | 185 Mbits/sec | 93.1 Mbits/sec | 189 Mbits/sec
 bf-cfb                | 231 Mbits/sec | 65.2 Mbits/sec | 294 Mbits/sec
 salsa20               | 251 Mbits/sec | 1.20 Gbits/sec | 486 Mbits/sec
 chacha20              | 650 Mbits/sec | 1.05 Gbits/sec | 534 Mbits/sec
 chacha20-ietf         | 653 Mbits/sec | 1.16 Gbits/sec | 548 Mbits/sec
 chacha20-ietf-poly1305| 283 Mbits/sec | 809 Mbits/sec  | 440 Mbits/sec

 - libsodium - 1.0.11-2
 - libmbedtls - 2.4.0-3
 - shadowsocks-libev - 3.0.3-1
