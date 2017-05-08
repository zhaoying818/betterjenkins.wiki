Welcome to the betterjenkins wiki!

JENKINS_JAVA_OPTIONS="-Djava.awt.headless=true -Dhudson.ClassicPluginStrategy.noBytecodeTransformer=true"

我在前面加一个nginx反向代理后很快，我新安装的jenkins页面打开需要好几分钟，用nginx的80端口访问一点问题没有，大家试一下是不是url里面带端口的问题，因为rpm安装的jenkins我修改80端口没成功，我不知道是js的问题还是我们的网络问题，估计是jenkins的js访问8080端口的url参数解析错误导致超时。

https://wiki.jenkins-ci.org/display/JENKINS/Access+Logging
