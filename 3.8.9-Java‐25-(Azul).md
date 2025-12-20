https://docs.azul.com/core/install/linux-ca-targz

```
curl -s -O https://cdn.azul.com/zulu/bin/zulu25.30.17-ca-jdk25.0.1-linux_x64.tar.gz
tar -xzvf zulu25.30.17-ca-jdk25.0.1-linux_x64.tar.gz -C /usr/lib/jvm
mv /usr/lib/jvm/zulu25.30.17-ca-jdk25.0.1-linux_x64 /usr/lib/jvm/zulu-jdk-25
sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/zulu-jdk-25/bin/java" 1
sudo update-alternatives --set java /usr/lib/jvm/zulu-jdk-25/bin/java
java -version
```