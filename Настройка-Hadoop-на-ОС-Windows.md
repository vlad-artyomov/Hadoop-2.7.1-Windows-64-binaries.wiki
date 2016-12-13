## Требования

- Windows 7 x64 или новее
- [Java SE Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- [Hadoop 2.7.1 для Windows](https://github.com/vlad-artyomov/Hadoop-2.7.1-Windows-64-binaries/releases/download/v2.7.1/hadoop-2.7.1.tar.gz)

## Конфигурация

1. Распакуйте Hadoop 2.7.1 в корень локального диска С.

2. Установите переменную среды _JAVA_HOME_. Затем добавьте _%JAVA_HOME%\bin_ в системную переменную _Path_. Убедитесь, что путь JAVA_HOME не содержит пробелов. Если ваш путь к каталогу с Java по умолчанию имеет пробелы, тогда используйте [Windows 8.3 Pathname](https://ru.wikipedia.org/wiki/8.3), например _C:\Progra~1\Java..._ вместо _C:\Program Files\Java..._
 
    ![1](https://cloud.githubusercontent.com/assets/9394989/21117760/225ae172-c0cc-11e6-9037-223539235d1a.PNG)

3. Установите переменную среды _HADOOP_HOME_ (например C:/hadoop-2.7.1). Затем добавьте _%HADOOP_HOME%\bin_ в системную переменную _Path_.

4. Проверьте, что все сделано правильно, выполнив в командной строке: 
    ```
    hadoop version
    ```

    В результате вы должны увидеть данные об установленной версии Hadoop, например:
    
    ![2](https://cloud.githubusercontent.com/assets/9394989/21118211/d44c809c-c0cd-11e6-8f4d-8968c1ab640a.png)


## Настройка Single Node кластера

Прежде чем запускать кластер, необходимо выполнить его первоначальную настройку. Для разработки и отладки используется псевдо-распределенный кластер, в котором каждый Hadoop демон работает в отдельном Java процессе. После настройки вы сможете быстро выполнять простые операции используя [Hadoop MapReduce](https://ru.wikipedia.org/wiki/MapReduce) и распределенную файловую систему Hadoop (HDFS).

Конфигурационные файлы находятся в директории _%HADOOP_HOME%\etc\hadoop_.

1. Откройте файл _hadoop-env.cmd_ в любом текстовой редакторе и добавьте в конец следующие строки:
    ```
    set HADOOP_PREFIX=%HADOOP_HOME%
    set HADOOP_CONF_DIR=%HADOOP_PREFIX%\etc\hadoop
    set YARN_CONF_DIR=%HADOOP_CONF_DIR%
    set PATH=%PATH%;%HADOOP_PREFIX%\bin
    ```

2. Откройте файл _core-site.xml_ в любом текстовой редакторе и убедитесь, что он содержит следующий конфигурационный ключ:
    ```
	<configuration>
		<property>
			<name>fs.default.name</name>
			<value>hdfs://0.0.0.0:19000</value>
		</property>
	</configuration>
    ```

3. Откройте файл _hdfs-site.xml_ в любом текстовой редакторе и добавьте следующий конфигурационный ключ:
    ```
	<configuration>
		<property>
			<name>dfs.replication</name>
			<value>1</value>
		</property>
	</configuration>
    ```

4. Откройте файл _slaves_ и убедитесь, что он содержит следующую запись:
    ```
    localhost
    ```
   
   В конфигурации по-умолчанию метаданные и файлы HDFS будут сохраняться в папке _tmp_ на текущем диске (в нашем случае - C:\tmp).

5. Откройте файл _mapred-site.xml_ в любом текстовой редакторе и добавьте следующую конфигурацию, заменяя _%USERNAME%_ на имя пользователя в Windows:
    ```
	<configuration>
		<property>
			<name>mapreduce.job.user.name</name>
			<value>%USERNAME%</value>
		</property>

		<property>
			<name>mapreduce.framework.name</name>
			<value>yarn</value>
		</property>

		<property>
			<name>yarn.apps.stagingDir</name>
			<value>/user/%USERNAME%/staging</value>
		</property>

		<property>
			<name>mapreduce.jobtracker.address</name>
			<value>local</value>
		</property>
	</configuration>
    ```

6. Наконец, откройте файл _yarn-site.xml_ в любом текстовой редакторе и добавьте следующие конфигурационные ключи:
    ```
	<configuration>
		<property>
		    <name>yarn.server.resourcemanager.address</name>
		    <value>0.0.0.0:8020</value>
		</property>

		<property>
		    <name>yarn.server.resourcemanager.application.expiry.interval</name>
		    <value>60000</value>
		</property>

		<property>
		    <name>yarn.server.nodemanager.address</name>
		    <value>0.0.0.0:45454</value>
		</property>

		<property>
		    <name>yarn.nodemanager.aux-services</name>
		    <value>mapreduce_shuffle</value>
		</property>

		<property>
		    <name>yarn.nodemanager.aux-services.mapreduce.shuffle.class</name>
		    <value>org.apache.hadoop.mapred.ShuffleHandler</value>
		</property>

		<property>
		    <name>yarn.server.nodemanager.remote-app-log-dir</name>
		    <value>/app-logs</value>
		</property>

		<property>
		    <name>yarn.nodemanager.log-dirs</name>
		    <value>/logs/userlogs</value>
		</property>

		<property>
		    <name>yarn.server.mapreduce-appmanager.attempt-listener.bindAddress</name>
		    <value>0.0.0.0</value>
		</property>

		<property>
		    <name>yarn.server.mapreduce-appmanager.client-service.bindAddress</name>
		    <value>0.0.0.0</value>
		</property>

		<property>
		    <name>yarn.log-aggregation-enable</name>
		    <value>true</value>
		</property>

		<property>
		    <name>yarn.log-aggregation.retain-seconds</name>
		    <value>-1</value>
		</property>

		<property>
	        <name>yarn.nodemanager.disk-health-checker.max-disk-utilization-per-disk-percentage</name>
	        <value>99.0</value>
		</property>

		<property>
		    <name>yarn.application.classpath</name>
		    <value>%HADOOP_CONF_DIR%,%HADOOP_COMMON_HOME%/share/hadoop/common/*,%HADOOP_COMMON_HOME%/share/hadoop/common/lib/*,%HADOOP_HDFS_HOME%/share/hadoop/hdfs/*,%HADOOP_HDFS_HOME%/share/hadoop/hdfs/lib/*,%HADOOP_MAPRED_HOME%/share/hadoop/mapreduce/*,%HADOOP_MAPRED_HOME%/share/hadoop/mapreduce/lib/*,%HADOOP_YARN_HOME%/share/hadoop/yarn/*,%HADOOP_YARN_HOME%/share/hadoop/yarn/lib/*</value>
		</property>
	</configuration>
    ```

## Запуск кластера и проверка работы

1. Форматируем файловую систему HDFS, используя следующую команду:
    ```
    hdfs namenode -format
    ```

    Если все прошло без ошибок, то вы увидите следующее:

    ![3](https://cloud.githubusercontent.com/assets/9394989/21119464/c0045212-c0d3-11e6-8ea7-0d2e61e19ff5.png)

2. Запускаем HDFS демонов. После выполнения следующей команды стартуют _NameNode_ и _DataNode_. Появившиеся консольные окна **не закрывать**, иначе HDFS упадет! 
    ```
    %HADOOP_HOME%\sbin\start-dfs.cmd
    ```
    
    Чтобы проверить работу HDFS, попробуйте выполнить следующие команды: первая скопирует файл на HDFS c хост-системы, а вторая выведет список файлов в корне файловой системы Hadoop:
    ```
    hadoop fs -put %HADOOP_HOME%/README.txt /
    hadoop fs -ls /
    ```

    ![4](https://cloud.githubusercontent.com/assets/9394989/21119938/e77e3f0e-c0d5-11e6-880d-19c45616e0c4.png)

3. Запускаем YARN демонов. Появившиеся консольные окна **не закрывать**, иначе YARN упадет! 
    ```
    %HADOOP_HOME%\sbin\start-yarn.cmd
    ```

4. Кластер должен подняться и работать. Чтобы проверить это, запустим подсчет слов на текстовом файле, который мы только что скопировали на HDFS:
    ```
    hadoop jar %HADOOP_HOME%\share\hadoop\mapreduce\hadoop-mapreduce-examples-2.7.1.jar wordcount /README.txt /out
    ```

    Результат выполнения будет выглядеть примерно так:

    ![5](https://cloud.githubusercontent.com/assets/9394989/21120891/97955c3e-c0da-11e6-8022-4fff85068f55.png)

    > Процесс выполнения MapReduce задач можно также посмотреть по адресу <http://localhost:8088/cluster/apps> в панели Resource Manager

    Если вы все сделали верно, то результаты операции подсчета слов будут лежать в каталоге _/out_ на HDFS:

    ![6](https://cloud.githubusercontent.com/assets/9394989/21120998/0858a192-c0db-11e6-8e99-0ebac30c6119.png)

5. Чтобы корректно завершить работу с Hadoop, необходимо выполнить следующие команды:
    ```
    %HADOOP_HOME%\sbin\stop-yarn.cmd
    %HADOOP_HOME%\sbin\stop-dfs.cmd
    ```

    > Если что-то пошло не так и возникают ошибки при последующем запуске, то удалите папки _tmp_ и _logs_ из корня диска С и повторите все шаги, начиная с форматирования HDFS.

## Дополнительная информация

- В данном руководстве использовалась программа [cmder](http://cmder.net/) для замены стандартной командной строки Windows на более удобную, с поддержкой ctrl+c/ctrl+v, а также вкладок.
- HDFS использует стандартные команды Linux для работы с файловой системой, поэтому полезно почитать [этот мануал](http://ubuntolog.ru/komandy-linux-dlya-raboty-s-fajlovoj-sistemoj.html).
- Больше теории по Hadoop: [тут](https://habrahabr.ru/post/240405/), [тут](https://habrahabr.ru/company/dca/blog/267361/) и еще [тут](https://habrahabr.ru/company/dca/blog/268277/).