# Quarkus Demo - Hello (with mkcert / SSL)

This demo shows how to have SSL for local domain specifically for development purposes using `mkcert`.

## Setup Local Domain - only for development

To setup a local domain `example.com`:

1. Edit `/etc/hosts` and enter: `127.0.0.1 example.com`
2. Test the domain by `ping example.com`.

## Install `mkcert`

Simplest way is to install via:

```Bash
brew install mkcert nss
```

Then install the root CA into your machine:

```Bash
mkcert -install
```

mkcert manages the root CA itself, you don't generate it. But to see where the root CA is installed:

```Bash
echo $(mkcert -CAROOT)/rootCA.pem
```

## Generate the SSL certs

Specifically for this demo, generate the certs in the `resources` folder.

1. cd into `resources`
2. `mkcert example.com "*.example.com" localhost 127.0.0.1 ::1`. This will generate both public and private PEM files.
3. Rename the public and private PEM files to `example-pub.pem` and `example-key.pem`.
3. Create a full chain PEM file with `cat example-pub.pem "$(mkcert -CAROOT)/rootCA.pem" > example-full.pem`

## Edit the `application.properties`

Enter these lines into the `application.properties` file.

```
quarkus.http.ssl.certificate.files=example-full.pem
quarkus.http.ssl.certificate.key-files=example-key.pem
```

## Run the demo

```Bash
quarkus dev
```

Then, open up the browser and points to `https://example.com:8443/hello`.
