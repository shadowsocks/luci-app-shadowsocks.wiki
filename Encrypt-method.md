加密方式的支持情况
---

                   | OpenSSL  | PolarSSL/mbedTLS
 ------------------|----------|------------------
 table             | Y        | Y
 rc4               | Y        | Y
 rc4-md5           | Y        | Y
 aes-128-cfb       | Y        | Y
 aes-192-cfb       | Y        | Y
 aes-256-cfb       | Y        | Y
 aes-128-ctr       | Y        | Y
 aes-192-ctr       | Y        | Y
 aes-256-ctr       | Y        | Y
 bf-cfb            | Y        | Y
 camellia-128-cfb  | Y        | Y
 camellia-192-cfb  | Y        | Y
 camellia-256-cfb  | Y        | Y
 cast5-cfb         | Y        | N
 des-cfb           | Y        | N
 idea-cfb          | Y        | N
 rc2-cfb           | Y        | N
 seed-cfb          | Y        | N
 salsa20           | Y        | Y
 chacha20          | Y        | Y
 chacha20-ietf     | Y        | Y

已过时的加密方式
---
这些加密方式因为缓慢或是不安全, 不要使用它们

 - table
 - rc4
 - des-cfb
