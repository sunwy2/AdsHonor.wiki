Welcome to the AdsHonor wiki!
{
"placements" :[{
    "placement_id" :xxx, // adshonor id
    "ad_count":1,
    "support_video": true,
    "load_type":0,  // 0 实时，1 backload  ，2 ...
  }]

  "user" : 
  {
    "user_id" : "xxx"
    "device_id" : "m.xxx"
    "beyla_id": "xxx" 
  }

 "app_info" : {
    "app_pkg":"com.lenovo.anyshare.gps",
    "app_ver": "4040538"
    "channel":"GOOGLEPLAY"
  }

  "target": {
     "forced_country" : "IN", // for test
     "forced_city" : "xx",  // fot test   
  }
    
  "device_info" : {
    "geo": {
        "lat":100,
        "lon":21,
        "station" : "xxx" //基站信息
    }

    "device_type": 2,
    "os_type":"android",
    "os_ver": "19",
    "screen_width": 100,
    "screen_height": 300,
    "manufacturer": "OPPO",
    "device_model": "OPPO+R7",
    "dpi": 360
    "network" : "WIFI", // 网络类型
    "mac" : "xxx"
    "imei" : "xxx"
    "imsi": "xxx"
    "gaid" : "xxx"
    "idfa" : "" //IOS
    "android_id" :"xxx",
    "timezone" : "GMT+08:00",//时区  是否需要？
    "lang" : en, // 设备语言
    "country" : "CN", // 国家
  }
}