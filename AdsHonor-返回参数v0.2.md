  ```
{
  "ret_code": 100, //待TSA 提供code列表
  "err_message": "no error"
  "placement_info": [
    {
      "ret_code": 1,
      "pos_id": 100,
      "ads": [
        {
          "ad_id":88,
          "imp_track_urls": [
            "http://imp_tracker1","http:imp_tracker2"
          ],
          "click_track_urls": [
            "http://click_tracker1","http://click_tracker2"
          ],
          "deeplink_url": "http://deeplink",
          "landing_page": "http://www.qq.com",
          "valid_imp_duration"：100000, //广告有效时长 不同来源有效时长不同
          "action_type": 1,
          "creative": { // 详情见下表}            

          "offline":{
            // 客户端入库属性
            "start_date": 1525708800000,[Long]
            //ad有效开始时间
             "end_date": 1526313600000,[Long]//ad 有效结束时间
            "track_end_date":1526313600000,[Long] //离线数据上报有效时间（曝光)
            "priority": 1, //优先级 用于cache多个ad 客户端选择
            "display_type": "always", //枚举 目前支持条件比较简单可以重新定义
             // 离线监测URL，
             "track_urls": ["http://www.adshonor.com", "http://www.thirdpart.com"]
             "network": 1, [int]//1wifi 2wifi+data 0不限

          }

          "video_ext": {
            "start_urls": [
              "http://start"
            ],
            "quarter_urls": [
              "http://quarter"
            ],
            "half_urls": [
              "http://half"
            ],
            "three_quarter_urls": [
              "http://three_quarter"
            ],
            "complete_urls": [
              "http://complete"
            ],
            "resume_urls": [
              "http://resume"
            ],
            "download_cond": 1, / wifi：1 ，不限制：0
            "auto_play": 1,//1:自动播放，0:点击播放
            "auto_play_cond": 1111, //点击播放传-1  只有自动播放的的时候才会取值 0:all,01:2g,10:3g,100:4g,1000:5g 多值二进制数与运算，转成10进制传给app客户端，这里0和1111的意思一样
            "play_type":0,//0:直接播放，1:详情页播放（客户端暂时不支持1
            "trans_limit": 1000
          }
        }
      ]
    }
  ],
}
  ```
 
 

---
 ```
    "creative": {
       "type" : 1,// 普通大图
       "creative_id" : 123,
       "creative_ver":1,
       "title":"xxx"
       "description" : "xx"
       "icon_url" :"http://xxx",
       "image_urls" : ["http://xxx1","http://xxx2"]
       "btn_txt":""
   }

    "creative": {
       "type" : 2, //普通单图
       "creative_id" : 123,
       "creative_ver":1,
       "image_urls" : ["http://xxx1","http://xxx2"]
       "layout_type": 0,[int]//用于启动屏样式1全屏0半屏 
    }
    
    "creative": {
       "type" : 3, //视频
       "creative_id" : 123,
       "creative_ver":1,
       "image_urls" : ["http://xxx1","http://xxx2"]
       "duration":20000,
       "play_url" :"http://" 播放地址
    }
    
        
    "creative": {
       "type" : 4 //Trans 品专广告
       "creative_id" : 123,
       "creative_ver":1,
       "transfer_pkg" : "xxx"， // 传输包名
       "size" :1000 //apk 大小 
       "icon_url" :"http://xxx",
       "image_urls" : ["http://xxx1","http://xxx2"],
       "title" :"xxx",
       "btn_txt":"xxx"
    }
    
    "creative": {
       "type" : 5 //JSTAG
       "creative_id" : 123,
       "creative_ver":1,
       "jstag" : "http://xxxx"，
       "width":-1,
       "height" :-1
    }
    
    "creative": {
       "type" : 6, // 多图  
       "effect_type" : 0 // 0 普通, 1  水平切换  2 圆圈动画；3 多图渐变
       //  9 : banner ; 10:Interstitial
        ..................
    }
    
   "creative": {
       //  7 : banner ; 9:Interstitial
        ..................
    }

    

