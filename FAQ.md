## Q1: 执行 mvn clean package -Dmaven.test.skip=true 下载很慢怎么办
1. 将用户目录下的 settings.xml 替换成 https://github.com/xiaozefeng/gitlab-transfer/settings.xml 的内容
2. 或者 mvn -s settings文件的全路径 clean package -Dmaven.test.skip=true

## Q2: 项目支持的版本是多少？
这个同步工具跟版本关系不大，跟 版本支持的 API 版本有关系
我的源gitlab版本是 12.7.5， 目标 gitlab 版本是 13.9.4
API版本都是 v4 , 所以目前支持 v4 的api ，如果需要支持v3以及以下，提PR

## 本项目核心技术？
1. spring boot
2. guava 
3. okhttp + retrofit