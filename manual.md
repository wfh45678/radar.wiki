## 安装
    git clone https://github.com/wfh45678/radar.git
    mvn install 
    # 运行服务端 
    cd radar-admin 
    java -jar radar-admin.jar
    # 运行引擎端
    cd radar-engine
    java -jar radar-engine.jar

## 数据库
    CREATE DATABASE IF NOT EXISTS radar DEFAULT CHARSET utf8 COLLATE utf8_general_ci;
    # 初始化数据库
    source radar-init.sql
## 配置
### 新建模型
初次熟悉系统的时候建议选择使用模板创建模型。
![主页](https://github.com/wfh45678/radar/blob/master/resources/images/02.png)
### 字段管理
查看刚才新建模型的字段，通过修改和增加调整模型。
![字段管理](https://github.com/wfh45678/radar/blob/master/resources/images/03.png)
### 预处理字段
系统自带一些插件用来对原始字段转换处理。
![字段管理](https://github.com/wfh45678/radar/blob/master/resources/images/04.png)
### 特征处理
定义我们需要关心的指标。
![字段管理](https://github.com/wfh45678/radar/blob/master/resources/images/05.png)
![字段管理](https://github.com/wfh45678/radar/blob/master/resources/images/06.png)
### Activation
模型的输出点，组合若干条特征，综合计分，通常定义两个分数线，一个是审核线（低分数表示需要人工审核，
一个拒绝线，表示次交易可以直接拒绝）
![规则管理](https://github.com/wfh45678/radar/blob/master/resources/images/0701.png)
![规则管理](https://github.com/wfh45678/radar/blob/master/resources/images/07.png)
### 构建模型
点击构建模型，Mongodb将会为模型创建索引信息
![构建模型](https://github.com/wfh45678/radar/blob/master/resources/images/08.png)

模型建立好了，赶紧测试一下吧！  [测试模型](https://github.com/wfh45678/radar/wiki/test)