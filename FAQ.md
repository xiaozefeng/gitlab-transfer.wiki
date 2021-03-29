## Q1: 执行 mvn clean package -Dmaven.test.skip=true 下载很慢怎么办
1. 将用户目录下的 settings.xml 替换成 https://github.com/xiaozefeng/gitlab-transfer/settings.xml 的内容
2. 或者 mvn -s settings文件的全路径 clean package -Dmaven.test.skip=true