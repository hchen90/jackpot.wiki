# Setup Server

## Generate key file and certificate

Before setting up settings, two files (private key file and public certificate) must be prepared.

Generally, we could generate self-signed certificate and key file:

``` bash
openssl genrsa -out sample.key 2048
openssl rsa -in sample.key -pubout -out sample.pub
openssl req -new -key sample.key -out sample.req -subj="/C=US/ST=NY/L=NY/O=HD/OU=dev/CN=jackpot/emailAddress=yourname@youremail"
openssl genrsa -out sample.ca 2048
openssl req -new -x509 -days 365 -key sample.ca -out sample.cac -subj="/C=US/ST=NY/L=NY/O=HD/OU=dev/CN=jackpot/emailAddress=yourname@youremail"
openssl x509 -req -days 3650 -in sample.req -CA sample.cac -CAkey sample.ca -CAcreateserial -out sample.crt
```

> `sample.key` and `sample.crt` are files we need. And substitutes `yourname@youremail` for your email address.

>> You could also use 3rd part certificates, such as [let's encrypt](https://letsencrypt.org/), and it's been used universally.

## Start server

``` bash
jackpot -k sample.key -c sample.crt -s helloworld
```

> Be ware of we used `helloworld` as serial.

If you want to host a web service in server, you should create a `cpio` archive, which contains all files in you website.

The shell script on `doc/rootfs.sh` may assist you to do that.

Then, you could start server in this way:

``` bash
jackpot -k sample.key -c sample.crt -s helloworld -e website.cpio
```

> `website.cpio` is the archive contains all files of your website.

# Setup Client

``` bash
jackpot -i 11.22.33.44 -s helloworld
```

> The server ip address is dependent on your host. You may need `ifconfig` to check it out. Then, replace `11.22.33.44` with your server ip address.