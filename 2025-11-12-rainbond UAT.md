rainbond迁移
待迁移服务：==华兴==、==海南无人机==、雄安应急森火防汛、==新疆应急==、雄安森火大模型（暂时不管）、==新疆对话模型==
带备份服务：==信号检测（已记录wiki）、雄安马拉松（已记录wiki）、辽源森火（已记录wiki）、app-generate（分支xqq）、森火saas（）==
带更新数据库：==沈阳无人机==
不清楚的服务：==原子能力、服务协调运管 都不管==

问题记录：
华兴：
~~~java
指挥端前端配置文件：
location /map-wms-api {
      proxy_pass http://113.44.130.250:7024; //地图服务可能不用变
      # 移除 URL 前缀
      proxy_set_header HOST $host;
      rewrite ^/map-wms-api/(.*)$ /$1 break;
    }
    location /live-api {                 //这个按理来说也不变
      proxy_pass http://down.liveutv.net;
      # 移除 URL 前缀
      rewrite ^/live-api/(.*)$ /$1 break;
    }
    location /datawork {             //这里配置感觉不对，指挥端前端应该不需要这个，因为没有发现任何文件上传服务 [apisix-dev](https://rainbond.csnd.com/#/team/bgcqtjo0/region/rainbond/components/gr7b9170/port)
      proxy_pass http://gra097e4:5000;
    }
    
    管理端：
        location /live-api {
      proxy_pass http://ngx-rtmp:8080; //这个不清楚
      # 移除 URL 前缀
      rewrite ^/prod-api/(.*)$ /$1 break;
    }
    location /datawork {
      proxy_pass http://172.16.1.20:18100; //这个好像是对得配置 平台组[apisix-dev](https://rainbond.csnd.com/#/team/bgcqtjo0/region/rainbond/components/gr7b9170/port)
    }
~~~ 


海南无人机：
【注意要找平台组获取apisix的最新地址】
【路径规划 如何配置挂载】（江苏、新疆、雄安）需要布置三个路径规划服务（注意海南无人机需要路径规划地域是哪里）

我将“应用组-维和”下 wh-earthfinder-xinjiang 、wh-earthfinder-jiangsu 、wh-earthfinder 三个服务 复制到“UAT集成-海南无人机”下后 分别显示缺少 
/data/osm/dev/xinjiang-latest.osm.pbf
/data/osm/dev/jiangsu-latest.osm.pbf
/data/osm/dev/hebei-latest.osm.pbf 文件，请协助配置相关挂载文件。
~~~ conf
后端使用到了file 服务 http://172.16.1.20:18102/ 【注意要找平台组】

调用到了172.16.1.20 60753 是路径规划 江苏
mqtt  tcp://172.16.1.20:60738 用的uat维和2025的不用管

~~~
新疆森火：【新疆路径规划】【dj-demo-web】
~~~
管理后端使用到了file 服务 http://172.16.1.20:18102/ 【注意要找平台组】
指挥后台 使用到了file 服务 http://172.16.1.20:18102/ 【注意要找平台组】
satellite:
      url: http://172.16.1.33:5003/satellite_image_query
    grid-risk:
      url: http://139.9.243.34:26701/xalh/api/v1/fireWeatherIndexs/list/range
    town-risk:
      url: http://139.9.243.34:26701/xalh/api/v1/town_datas/range
    spread:
      url: http://172.16.1.31:6910/predict_fire_action_v2
    satellite-analysis:
      url: http://172.16.1.33:5001/satellite_query
    satellite-images:
      url: http://172.16.1.33:5002/satellite_image_query
    coverage-analysis:
      url: http://172.16.1.33:5000/monitor_coverage_info
    xwsk:
      earth-path-finder: http://172.16.1.20:60848/EarthPathfinderApiService/route【新疆的】
      
依赖18093 [dj-demo-web(8080)]




~~~
应急【大疆】【平台api-six】【路径规划】
~~~~
需要
    # 大疆无人机
    location /uav-api {
      proxy_pass http://172.16.1.20:18093;
      rewrite ^/uav-api/(.*)$ /$1 break;
    }
    很多地方用到了dataWork


	# 大疆无人机
	location /uav-api {
	  proxy_pass http://172.16.1.20:18093;
      rewrite ^/uav-api/(.*)$ /$1 break;
    }


配置文件筛查：
    satellite:
      url: http://172.16.1.33:5003/satellite_image_query
    grid-risk:
      url: http://139.9.243.34:26701/xalh/api/v1/fireWeatherIndexs/list/range
    town-risk:
      url: http://139.9.243.34:26701/xalh/api/v1/town_datas/range
    spread:
      url: http://172.16.1.31:6910/predict_fire_action_v2
    satellite-analysis:
      url: http://172.16.1.33:5001/satellite_query
    satellite-images:
      url: http://172.16.1.33:5002/satellite_image_query
    coverage-analysis:
      url: http://172.16.1.33:5000/monitor_coverage_info
    xwsk:
      earth-path-finder: http://172.16.1.20:12019/EarthPathfinderApiService/route
      
          satellite-record:
      url: http://172.16.1.33:5005/flood_prevention_inquire

管理端-前端可以运行
平台-防汛-前端 可以
管理端-森火-后端 可以运行
平台-森火-后端 由develop分支进行修改 删除apt
平台-防汛-后端  可以运行

平台-森火-前端 


