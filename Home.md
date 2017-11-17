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
![截图](https://github.com/fxltsbl3855/mini-xdiamond/blob/master/img/%E4%BB%A3%E7%A0%81%E6%88%AA%E5%9B%BE2.png)
![截图3](https://github.com/fxltsbl3855/mini-xdiamond/blob/master/img/%E4%BB%A3%E7%A0%81%E6%88%AA%E5%9B%BE3.png)

## 3 项目中使用
`

		Integer vv = XDConfigUtil.get("task.interval",Integer.class);
		Integer vv2 = XDConfigUtil.get("task.interval",Integer.class,15);

		Double dd =  XDConfigUtil.get("localkey1",Double.class);
		Double dd2 =  XDConfigUtil.get("localkey1",Double.class,0D);

		String aa = XDConfigUtil.get("log.level");
		String aa2 = XDConfigUtil.get("log.level","");
`
