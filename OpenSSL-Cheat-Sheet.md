# Convert PEM and DER

* PEM to DER
```
$ openssl x509 -inform PEM -in file.pem -outform DER -out file.der
```

* DER to PEM
```
$ openssl x509 -inform DER -in file.der -outform PEM -out file.pem
```
Replace "x509" to "rsa" or "dsa" when you convert RSA key or DSA.