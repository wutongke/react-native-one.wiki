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


## 阅读列表
> http://v3.wufazhuce.com:8000/api/reading/index/{107}

返回：
```
{  
   res:0,
   data:{  
      essay:[  
         {  
            content_id:"1544",
            hp_title:"奔丧",
            hp_makettime:"2016-10-03 21:00:00",
            guide_word:"死掉的人其实是他自己，他正在给自己送葬。白色的纸钱漫天飞舞，打在他脸上，等到他把纸钱从脸上抠起来时，他才发现自己已经哭了。",
            author:[  
               {  
                  user_id:"4814913",
                  user_name:"远子",
                  web_url:"http://image.wufazhuce.com/FpxK_69dEyDmVThtzxgiKz0iV4bD",
                  desc:"远子，作家。@远子归",
                  wb_name:""
               }
            ],
            has_audio:true
         },
         {  
            content_id:"1539",
            hp_title:"不老的星星",
            hp_makettime:"2016-09-24 21:00:00",
            guide_word:"十五岁的一切，都应该是一场秘密。",
            author:[  
               {  
                  user_id:"4814921",
                  user_name:"郑执",
                  web_url:"http://image.wufazhuce.com/FgN24DwFxg7HZACRAk8t93EsDzbn",
                  desc:"郑执，作家、编剧。@郑执",
                  wb_name:"郑执"
               }
            ],
            has_audio:true
         }
      ],
      serial:[  
         {  
            id:"183",
            serial_id:"33",
            number:"3",
            title:"玩家·第三话",
            excerpt:"什么叫做好好表现？是指再也不提出“发一笔横财”这种荒唐的事件，还是不管事件多荒唐都努力完成它？陆仁甲自己也没想明白。",
            read_num:"27400",
            maketime:"2016-10-01 21:00:00",
            author:{  
               user_id:"4813765",
               user_name:"夜X",
               web_url:"http://image.wufazhuce.com/Fkr-24izoJEPeeKJ0Zwga9xB325N",
               desc:"作家，编剧。公众号：不投币故事贩卖机"
            },
            has_audio:false
         },
         
         {  
            id:"173",
            serial_id:"32",
            number:"13",
            title:"我在三十岁的第一年·第十三话",
            excerpt:"说得好像我们过了三十，就会遇见善良勤劳勇敢，毫无缺点的男人一样。我现在才明白，精明世故全是因为理智还在，一旦感情占上风，还不是变得一样蠢。",
            read_num:"231601",
            maketime:"2016-09-10 21:00:00",
            author:{  
               user_id:"4808838",
               user_name:"毛利",
               web_url:"http://image.wufazhuce.com/Fl3AgUQb4i6WocmORrnhMPkcDkV4",
               desc:"毛利，专栏作家。"
            },
            has_audio:false
         }
      ],
      question:[  
         {  
            question_id:"1493",
            question_title:"安吉丽娜·朱莉是中国女性学习的榜样吗？",
            answer_title:"汤店长答皮特先生：",
            answer_content:"没有人想要去探寻生活的意义，也没有人想要去要求更多，毕竟，女孩们都在抢着做一件看上去很有逻辑的事：在正确的年龄做正确的事情。",
            question_makettime:"2016-10-03 21:00:00"
         },

         {  
            question_id:"1482",
            question_title:"你做过哪些“酷到没朋友”的事？",
            answer_title:"网友答@一个App工作室 ：",
            answer_content:"酷这件事情本身啊，就很容易没朋友。",
            question_makettime:"2016-09-24 21:00:00"
         }
      ]
   }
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
