# What you need
To add a certificate you will need 2 files
- A .cert file
- A . key file

>If you need to get a certificate for your website, you can generate a 
>self signed one here https://www.selfsignedcertificate.com/<br> Or you can buy one here https://www.ssl.com/<br>
> Web browsers will not trust your website if you use a self signed

# How to add create cert.json

Once you have obtained your certificate you need to create a ``` cert.json ``` File<br>
And add add the following fields.

```json
{
    "enableTLS": true,
    "crt_file": "localhost.cert",
    "key_file": "localhost.key"
}
```

 