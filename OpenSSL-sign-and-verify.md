Sign a file and produce signature as base64 text
`openssl dgst -sha512 -sign signing_privkey.pem image.img | base64 -w 0`

Verify a file from base64 signature