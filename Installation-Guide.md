## Installation Tencent Kona

Get Tencent Kona binary from [Releases](https://github.com/Tencent/TencentKona-17/releases), e.g. TencentKona-17.0.0.b1-jdk_linux-x86_64.tar.gz
```
cd <Install_Path>
tar -zxvf TencentKona-17.0.0.b1-jdk_linux-x86_64.tar.gz
export JAVA_HOME=<Install_Path>/TencentKona-17.0.0.b1
export PATH=${JAVA_HOME}/bin:$PATH
```

### Verify Tencent Kona Version
The output of java -version should like:
```
bash#> java -version
openjdk version "17" 2021-10-13 LTS
OpenJDK Runtime Environment TencentKonaJDK (build 17+35-LTS)
OpenJDK 64-Bit Server VM TencentKonaJDK (build 17+35-LTS, mixed mode, sharing)
```