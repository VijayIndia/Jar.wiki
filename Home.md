					     Index:   
                                                1.DataSource Jar

**DataSource Jar:**

		There are 2 jars available 

1.[Apache commons DBCP](https://mvnrepository.com/artifact/commons-dbcp/commons-dbcp)

2.[Spring jdbc DriverManagerDataSource](https://mvnrepository.com/artifact/org.springframework/spring-jdbc)


<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Apache Commons</b></th>
    <th class="tg-yw4l"><b>Spring JDBC</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Connection Pooling is used</td>
    <td class="tg-yw4l">Establishes a new connection every time</td>
  </tr>
</table>

We need to **choose** **"Apache DBCP"** because it supports connection pooling.[Reference Url](https://stackoverflow.com/questions/17945137/spring-drivermanagerdatasource-vs-apache-basicdatasource)
