##  图文接口
>http://v3.wufazhuce.com:8000/api／hp/bymonth/{month}  
eg."2016-05"

```
{  
   res:0,
   data:[  
      {  
         hpcontent_id:"1391",
         hp_title:"VOL.1363",
         author_id:"-1",
         hp_img_url:"http://image.wufazhuce.com/FvEmpGsdb8f11DLSBadSojVDHlCW",
         hp_img_original_url:"http://image.wufazhuce.com/FvEmpGsdb8f11DLSBadSojVDHlCW",
         hp_author:"waiting&卜粒 作品",
         ipad_url:"http://image.wufazhuce.com/FouBSWDMF5WxrnIlnsNZm5MRTeno",
         hp_content:"我的恋爱观只有四个字，比肩作战。如果下雨了，我们就打一把伞。如果没有伞，我们就撑一件大衣。如果没有大衣，有什么了不起的，大不了就一起淋啊。by 肖诗瑶",
         hp_makettime:"2016-06-30 23:00:00",
         last_update_date:"2016-06-24 14:55:27",
         web_url:"http://m.wufazhuce.com/one/1391",
         wb_img_url:"",
         praisenum:56115,
         sharenum:6516,
         commentnum:455
      },
      {  
         hpcontent_id:"1358",
         hp_title:"VOL.1334",
         author_id:"-1",
         hp_img_url:"http://image.wufazhuce.com/Ft977TNKyftf-8HEWQDQvUMOYnwn",
         hp_img_original_url:"http://image.wufazhuce.com/Ft977TNKyftf-8HEWQDQvUMOYnwn",
         hp_author:"森林图书馆&Lylean lee 作品",
         ipad_url:"http://image.wufazhuce.com/FtrP2BZFMY-w83Ndr9SPuWLu1k0r",
         hp_content:"即使在清贫的岁月，也不能失去对幸福美好的向往，那些摆脱平庸的梦总能编制我们简单的生活，为我们简单的时光点缀希望。不能说我们总要多热爱生活，但总要有一颗懂得欣赏和珍惜的心。 from《布鲁克林有棵树》",
         hp_makettime:"2016-06-01 23:00:00",
         last_update_date:"2016-05-24 11:15:19",
         web_url:"http://m.wufazhuce.com/one/1358",
         wb_img_url:"",
         praisenum:41108,
         sharenum:5981,
         commentnum:65
      }
   ]
}
```

## 阅读banner接口
 >http://v3.wufazhuce.com:8000/api/reading/carousel

返回：
```
{  
   res:0,
   data:[  
      {  
         id:"107",
         title:"玩家",
         cover:"http://image.wufazhuce.com/FnzElQ_wfubRltil-Ij4Isu3eMRZ",
         bottom_text:"网络时代，根本就没有什么是真正的秘密。",
         bgcolor:"#212f2f",
         pv_url:"http://v3.wufazhuce.com:8000/api/reading/carousel/pv/107"
      },
      {  
         id:"93",
         title:"when can I see u again",
         cover:"http://image.wufazhuce.com/Ft-qdMcLzjIWYp0ez_gaF-East7p",
         bottom_text:"“千万别对自己残忍，快乐的时候就去快乐，今朝有酒今朝醉，别浪费了好时光去思考未来何时伤心掉眼泪。”",
         bgcolor:"#2f2f37",
         pv_url:"http://139.129.116.86:8000/api/reading/carousel/pv/93"
      }
   ]
}
```


## 阅读banner详情
> http://v3.wufazhuce.com:8000/api/reading/index/{107}

返回：
```
{  
   res:0,
   data:[  
      {  
         date:"2015-04-16",
         items:[  
            {  
               time:"2015-04-16 22:00:00",
               type:3,
               content:{  
                  question_id:"948",
                  question_title:"任性和至情至性的区别是什么？",
                  answer_title:"小宇山答：",
                  answer_content:"举个例子吧：至情至性是一个人想念你时会冒着大雨走几公里去找你；任性是一个人想见你时要你冒着大雨走几公",
                  question_makettime:"2015-04-16 22:00:00"
               }
            },
            {  
               time:"2015-04-16 22:00:00",
               type:1,
               content:{  
                  content_id:"1002",
                  hp_title:"我心飞翔",
                  hp_makettime:"2015-04-16 22:00:00",
                  guide_word:"在吃吃喝喝的场合你可能被一个紧急call叫回去返工，但是几乎没有人在拉撒的场所被拖走，更多的是听到隔壁的隔壁吞云吐雾之际用很屌的语气回着电话——“操，还让不让人好好拉屎啦！”",
                  author:[  
                     {  
                        user_id:"4814878",
                        user_name:"耳东每",
                        web_url:"",
                        desc:"耳东每，前申花条线记者。",
                        wb_name:"耳东每"
                     }
                  ],
                  has_audio:false
               }
            }
         ]
      },
      {  
         date:"2015-04-15",
         items:[  
            {  
               time:"2015-04-15 22:00:00",
               type:3,
               content:{  
                  question_id:"950",
                  question_title:"人为何爱管闲事？",
                  answer_title:"@连岳lianyue 答愿望船：",
                  answer_content:"隐私被人追问，管闲事的人包围了你，这可能是人最痛苦的经验。而管闲事的人不这么认为，他们像看脱衣舞一样",
                  question_makettime:"2015-04-15 22:00:00"
               }
            },
           {  
               time:"2015-04-12 22:00:00",
               type:1,
               content:{  
                  content_id:"1005",
                  hp_title:"没在一起挺好的",
                  hp_makettime:"2015-04-12 22:00:00",
                  guide_word:"我不是喜欢你，而是习惯有你，我不是失去了你，而是失去了最好的青春。",
                  author:[  
                     {  
                        user_id:"4813530",
                        user_name:"张皓宸",
                        web_url:"http://image.wufazhuce.com/Fth0eY24_Bu3I-o0T5LCRB-QzvCo",
                        desc:"作家、编剧，「一个」常驻作者。@张皓宸",
                        wb_name:"@张皓宸"
                     }
                  ],
                  has_audio:false
               }
            }
         ]
      }
   ]
}
```


## 电影接口
> http://v3.wufazhuce.com:8000/api/movie/list/{page}

返回：
```
{  
   res:0,
   data:[  
      {  
         id:"139",
         title:"从你的全世界路过",
         verse:"",
         verse_en:"",
         score:"84",
         revisedscore:"0",
         releasetime:"2016-09-29 00:00:00",
         scoretime:"2016-09-30 00:00:00",
         cover:"http://image.wufazhuce.com/FhZUf-qlYAKHf1FAioBwj8RIa962",
         servertime:1475465231
      },
      
      {  
         id:"120",
         title:"喊·山",
         verse:"",
         verse_en:"",
         score:"66",
         revisedscore:"0",
         releasetime:"2016-08-26 00:00:00",
         scoretime:"2016-08-27 00:00:00",
         cover:"http://image.wufazhuce.com/FtsTgZv4blmqGFY3Lsd1KK98tAoo",
         servertime:1475465231
      }
   ]
}
```



## 电影详情
> http://v3.wufazhuce.com:8000/api/movie/detail/{id}
eg: 139

返回：
```
{  
   res:0,
   data:{  
      id:"139",
      title:"从你的全世界路过",
      indexcover:"http://image.wufazhuce.com/FhZUf-qlYAKHf1FAioBwj8RIa962",
      detailcover:"http://image.wufazhuce.com/FrfzzfpFxkorhgZwG_uDcwY6zCG9",
      video:"http://music.wufazhuce.com/lmwFt3afnP6dEzWu9Lr976IL4XVR",
      verse:"",
      verse_en:"",
      score:"84",
      revisedscore:"0",
      review:"当前用户评分：84",
      keywords:"王菲BGM;都是CP;正能量满满;最傻VS最纯;太子妃大荧幕秀",
      movie_id:"305349438",
      info:"编剧: 张嘉佳 导演: 张一白 主演: 邓超 / 白百何 / 杨洋 / 张天爱 / 岳云鹏 / 杜鹃 / 柳岩 类型: 喜剧 / 爱情 制片国家/地区: 中国大陆 ",
      officialstory:"极具国民号召力的邓超此次饰演电台落魄DJ陈末； 90后人气全能艺人杨洋饰演呆萌理工男茅十八，并介绍自己戏中的CP——敢爱敢恨的女警荔枝，由“票房女王”白百何饰演；在大数据下飞跃成长的人气女星张天爱饰演电台实习生幺鸡，备受观众喜爱的青年相声演员岳云鹏突破众人对其的喜剧印象，饰演用情至深的猪头；“气质女神”杜鹃一改银幕“国民初恋”的形象，饰演性格果敢的都市女强人小容；多栖全能艺人柳岩则饰演猪头的校花女友燕子。 电影描述了陈末和两个好兄弟‘全城最傻’的猪头和‘全城最纯’的茅十八在横冲直撞的生活里面临的人生最大的转折点，陈末遇见神秘的幺鸡，猪头打造惨烈的婚礼，茅十八经历最悲伤的别离，梦想、爱情、友情都受到极大的考验。当这群人的生活一点点崩塌之时，往事也一点点揭开。",
      charge_edt:"（责任编辑：高梦苒）",
      web_url:"http://m.wufazhuce.com/movie/139",
      praisenum:0,
      sort:"25",
      releasetime:"2016-09-29 00:00:00",
      scoretime:"2016-09-30 00:00:00",
      maketime:"2016-09-27 10:55:00",
      last_update_date:"2016-09-27 10:56:54",
      read_num:"93400",
      photo:[  
         "http://image.wufazhuce.com/FmB9c8hDvFhD-BbpGp0JZPqXJHCL",
         "http://image.wufazhuce.com/FjAYfJKlR3cJUM1zNROk-VhFs2Nm",
         "http://image.wufazhuce.com/Fqf95gMUJP09HMRXUHrpB11_b72z",
         "http://image.wufazhuce.com/FjqJzLAnGe3enWHUoBq8L13fF8Mo",
         "http://image.wufazhuce.com/FuZBsg_73T29NS6kgkmZT8kawZT2"
      ],
      sharenum:766,
      commentnum:1199,
      servertime:1475465915
   }
}
```



## 文章接口
> http://v3.wufazhuce.com:8000/api/essay/{id}
eg: 139

返回
```
{
res: 0,
data: {
content_id: "139",
hp_title: "孔明灯",
sub_title: "",
hp_author: "察察",
auth_it: "察察，写作者、学生",
hp_author_introduce: "（责任编辑：卫天成）",
hp_content: "张雄跟着几个半老的同事一起下了飞机。一月里的澳洲冷暖适宜。他在机场的免税店里见到了妻子再三嘱咐买回家的澳洲羊油面霜，“只有那个比较合算，”她说；于是他询问导游回程...",
hp_makettime: "2013-02-03 00:00:00",
wb_name: "0",
wb_img_url: "http://image.wufazhuce.com/FgXoPN3u7uHbUINmbMUdPbm8YgMz",
last_update_date: "2015-12-25 15:33:58",
web_url: "http://m.wufazhuce.com/article/139",
guide_word: "他对她的需要是跟她无关的，是软弱而自私的。",
audio: "",
author: [
{
user_id: "4814726",
user_name: "察察",
web_url: "",
desc: "察察，写作者、学生",
wb_name: ""
}
],
praisenum: 2838,
sharenum: 2,
commentnum: 3
}
}
```
