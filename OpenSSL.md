# Generate self-signed certificate
##### [SHA256]
`openssl req -newkey rsa:2048 -SHA256 -new -nodes -x509 -days 3650 -keyout key.pem -out cert-sha256.pem`

##### [MD5]
`openssl req -newkey rsa:2048 -MD5 -new -nodes -x509 -days 3650 -keyout key.pem -out cert-md5.pem`