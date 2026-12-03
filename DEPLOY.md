# DEPLOY.md — studentscore 部署说明

目标：一个没有参与开发的人，按本文档可在干净环境中从零部署并完成访问验证。

## 一、环境前提

| 项 | 要求 | 说明 |
| --- | --- | --- |
| 操作系统 | Windows 10/11 或 Linux | 本文档命令以 Windows 为例，Linux 差异处单独标注 |
| JDK | **JDK 8**（`java -version` 显示 1.8.x） | 工程编译级别为 1.8，不要用 JDK 17+ 编译 |
| Maven | 3.9.x | `mvn -v` 可用 |
| Tomcat | **Tomcat 9.0.x** | 必须是 9，不能用 10+：10 起改为 `jakarta.*` 命名空间，本工程使用 `javax.servlet.*`，部署到 10 会直接 404 / 类加载失败 |
| MySQL | 8.0 | 需本机可连，默认端口 3306 |
| 端口 | 8080 未被占用 | 占用时改 `conf/server.xml` 的 Connector port |

## 二、获取代码

```bash
git clone <本仓库地址> studentscore
cd studentscore
```

## 三、初始化数据库

```bash
mysql -uroot -p < src/main/resources/sql/studentscore.sql
```

脚本动作：创建 `studentscore` 库与数据表，写入演示数据（含 3 个演示账号、15 名学生与 75 条成绩，具体条目以脚本内容为准）。

验证：

```sql
mysql -uroot -p -e "use studentscore; select count(*) from student; select count(*) from score;"
```

预期两行计数分别为 15 与 75。

## 四、配置数据库连接

编辑 `src/main/resources/jdbc.properties`（仓库中为模板值，需按本机修改）：

```properties
jdbc.url=jdbc:mysql://localhost:3306/studentscore?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai
jdbc.username=root
jdbc.password=你的本机口令
```

不要在源码中硬编码连接参数，Druid 统一从该文件读取。

## 五、构建

```bash
mvn clean package
```

成功标志：控制台出现 `BUILD SUCCESS`，产物 `target/studentscore.war`。

> `finalName` 为 `studentscore`，决定了部署后的上下文路径 `/studentscore`；如自行改名，后续访问地址需同步修改。

## 六、部署与启动

```bash
copy target\studentscore.war %TOMCAT_HOME%\webapps\
%TOMCAT_HOME%\bin\startup.bat
```

Linux：

```bash
cp target/studentscore.war $TOMCAT_HOME/webapps/
$TOMCAT_HOME/bin/startup.sh
```

**注意**：war 复制后 Tomcat 需要先解压 war 再初始化 Spring 容器，本工程实测约需 15 秒；这段时间内访问会得到 404，属正常现象，等日志出现 `Server startup` 后再访问。

启动异常无窗口、无日志时，改用前台方式启动以便观察输出：

```bash
cd %TOMCAT_HOME%\bin
catalina.bat run
```

## 七、部署后自检与访问验证

1. 查日志：`logs\catalina.<日期>.log` 中出现 `Deployment of web application archive ... studentscore.war has finished` 与 `Server startup in ... ms`。
2. 访问登录页：<http://localhost:8080/studentscore/login>，返回 200 即容器与应用就绪。
3. 登录（口令均为 `123456`）：管理员 `admin`、教师 `teacher`、学生 `2024001`，进入工作台看到学生 15 人、班级 1 个、课程 5 门、均分 75.4。
4. 接口级自检（可选，需携带会话）：

   ```bash
   curl -i -c cookie.txt -d "username=teacher&password=123456" http://localhost:8080/studentscore/login
   curl -i -b cookie.txt http://localhost:8080/studentscore/score/list
   ```

   第二条返回 200 且响应体含成绩数据，说明「应用就绪 + 数据库连接可用」；若返回登录页 HTML，说明未携带 `JSESSIONID`，被登录 Filter 拦截。

## 八、跨设备访问（同局域网）

将地址中的 `localhost` 换成本机局域网 IP（`ipconfig` 查看，形如 `http://192.168.1.20:8080/studentscore/`），并在防火墙为 8080 放行入站规则：

```bash
netsh advfirewall firewall add rule name="Tomcat8080" dir=in action=allow protocol=TCP localport=8080
```

随后在同一局域网的电脑或手机浏览器打开该地址即可。

## 九、故障分支

| 现象 | 定位 | 处置 |
| --- | --- | --- |
| 浏览器提示无法访问，8080 无监听 | Tomcat 未真正启动，或 startup.bat 静默失败 | 用 `catalina.bat run` 前台启动看报错；查 `logs` 最后一条是否只有停止记录 |
| 访问 `/studentscore/` 返回 404 | war 尚未解压完成，或 war 名称与访问路径不一致，或应用启动失败 | 等 15 秒重试；核对 `webapps` 下是否生成同名目录；查日志是否有 `Exception` |
| 启动日志 `Access denied for user` | `jdbc.properties` 口令与本机 MySQL 不一致 | 改配置后重启，不要改源码 |
| `Communications link failure` | MySQL 未启动或端口/时区参数错误 | 启动 MySQL 服务，确认 3306 与 `serverTimezone` |
| 页面 500，日志 `NoClassDefFoundError: javax/servlet/...` | 部署到了 Tomcat 10+ | 换回 Tomcat 9.0.x |
| 所有请求被跳回登录页 | 未登录或会话失效 | 正常拦截行为；先登录拿到 `JSESSIONID` |
| 中文乱码 | 请求未按 UTF-8 解码 | 确认编码 Filter 生效，检查 `server.xml` 的 `URIEncoding` |

## 十、卸载 / 重部署

```bash
%TOMCAT_HOME%\bin\shutdown.bat
rd /s /q %TOMCAT_HOME%\webapps\studentscore
del %TOMCAT_HOME%\webapps\studentscore.war
```

重新复制新 war 后启动即可；数据库数据不会被清除，需要重置时重跑第三节脚本。