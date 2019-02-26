## Install Oracle JCE jars

```bash
cd /tmp/
curl -k -LO "http://download.oracle.com/otn-pub/java/jce/8/jce_policy-8.zip" -H 'Cookie: oraclelicense=accept-securebackup-cookie' && unzip jce_policy-8.zip
rm jce_policy-8.zip
cd "$(/usr/libexec/java_home)/jre/lib/"
sudo tar czf security_backup.tar.gz security
sudo cp -v /tmp/UnlimitedJCEPolicyJDK8/*.jar "$(/usr/libexec/java_home)/jre/lib/security"
```