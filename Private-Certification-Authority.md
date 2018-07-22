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
I use Sub CA to issue certificates. Root CA is used for create Sub CA, only once. When Sub CA is created, I never modify Root CA config.

# Directory Tree
In this repository, root-ca and sub-ca use the same directory "root-ca".
```
[root-ca]
  |
  +---[certs]    place certificates
  +---[db]       place crlnumber, serial, index
  +---[private]  place private keys (important)
```
