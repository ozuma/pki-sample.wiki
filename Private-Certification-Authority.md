Let's create a Private Certification Authority(CA).

# Abstract

```
[Root CA]
  |
  +---[Sub CA]
          |
          +-----[Certificate 1]
          +-----[Certificate 2]
          +-----[Certificate 3]
            ..........
```
You use Sub CA to issue certificates. Root CA is used for create Sub CA, only once. When Sub CA is created, you never modify Root CA config.

# Directory Tree
All password of private key is "password".
```
[root-ca]
  |
  +---[certs]    place certificates
  +---[db]       place crlnumber, serial, index
  +---[private]  place private keys (important)
[sub-ca]
  |
  +---[certs]    place certificates
  +---[db]       place crlnumber, serial, index
  +---[private]  place private keys (important)
[mycert]         place Certificates, Server key, CSR
```
