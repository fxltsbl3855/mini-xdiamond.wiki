# 应用接入方式 
## 1 项目pom.xml中加入client依赖：
`

        <dependency>
            <groupId>io.github.hengyunabc.xdiamond</groupId>
            <artifactId>xdiamond-client</artifactId>
            <version>1.0.4</version>
        </dependency>

`

## 2 项目中配置spring文件

`
<bean class="io.github.xdiamond.client.spring.XDConfigLoader" >
		<!-- 对于本地临时要修改的配置，方法1：可以像下面这样配置，注意(locations和location二选一)不要提交到代码库里 local.properties中配置key value，文件放在classes同级即可-->
		<!--<property name="locations">-->
			<!--<list>-->
				<!--<value>classpath:jdbc.properties</value>-->
				<!--<value>classpath:local.properties</value>-->
			<!--</list>-->
		<!--</property>-->
		<property name="propertiesArray">
			<util:list>
			<!-- 对于本地临时要修改的配置，方法2：可以像下面这样配置，注意不要把util:properties的内容提交到代码库里 -->
 				<!--<util:properties>-->
 					<!--<prop key="log.level">TRACE</prop>-->
 				<!--</util:properties>-->
				<bean class="java.util.Properties" factory-bean="xDiamondConfig"
					factory-method="getProperties">
				</bean>
			</util:list>
		</property>
	</bean>


	<context:component-scan base-package="io.github.xdiamond.client">
	</context:component-scan>

`
