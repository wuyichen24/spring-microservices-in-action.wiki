## Install Oracle JCE jars

```bash
cd /tmp/
curl -k -LO "http://download.oracle.com/otn-pub/java/jce/8/jce_policy-8.zip" -H 'Cookie: oraclelicense=accept-securebackup-cookie' && unzip jce_policy-8.zip
rm jce_policy-8.zip
cd "$(/usr/libexec/java_home)/jre/lib/"
sudo tar czf security_backup.tar.gz security
sudo cp -v /tmp/UnlimitedJCEPolicyJDK8/*.jar "$(/usr/libexec/java_home)/jre/lib/security"
```

## Set up an encryption key

If you run the config server in command-line
export ENCRYPT_KEY=IMSYMMETRIC
If you run the config server in Eclipse, you need to add this environment variable into the run configuration of the application start class of the config server.
<pic>

## Get the encrypted value of the password

Make a HTTP POST request to the config server to get the encrypted value
```
METHOD:POST
URL:http://localhost:8888/encrypt
BODY:6ytow2-;S3lA
```