## Installation Tencent Kona

### Install with binary
Get Tencent Kona binary from [Releases], e.g. TencentKona-17.0.0.b1-jdk_linux-x86_64.tar.gz
```
cd <Install_Path>
tar -zxvf TencentKona-17.0.0.b1-jdk_linux-x86_64.tar.gz
export JAVA_HOME=<Install_Path>/TencentKona-17.0.0.b1
export PATH=${JAVA_HOME}/bin:$PATH
```

### Install with SDKMAN
[SDKMAN] already supports Tencent Kona, please list the releases at first,
```
$ sdk list java | grep kona
Tencent       |     | 17.0.7       | kona    |            | 17.0.7-kona
              |     | 11.0.19      | kona    |            | 11.0.19-kona
              |     | 8.0.372      | kona    |            | 8.0.372-kona
```
and then install a release like the below command,
```
$ sdk install java 17.0.7-kona
```

### Verify Tencent Kona Version
The output of java -version should like:
```
bash#> java -version
openjdk version "17" 2021-10-13 LTS
OpenJDK Runtime Environment TencentKonaJDK (build 17+35-LTS)
OpenJDK 64-Bit Server VM TencentKonaJDK (build 17+35-LTS, mixed mode, sharing)
```

[Releases]:
<https://github.com/Tencent/TencentKona-17/releases>

[SDKMAN]:
<https://sdkman.io/>