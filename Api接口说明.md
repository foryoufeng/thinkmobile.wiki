接口约定：所有成功的数据的返回都放在了list中,如{“list”:”name”},{“list”:[{“username”:”jim”},{“password”,”123”}]}等
失败的数据直接返回0  如没有数据，或者请求出错等都会返回0
1.关注模块接口调用请求说明 
2.首页模块接口调用请求说明
3.添加关注接口调用请求说明
4.显示关注接口调用请求说明
5.商品详细信息接口调用请求说明
6.分类模块接口调用请求说明
7.部落模块接口调用请求说明
8.我模块的接口调用请求说明
9.全部订单接口调用请求说明
10.待付款接口调用请求说明
11.待发货接口调用请求说明
12.待收货接口调用请求说明
13.退款售后接口调用请求说明
14.我的购物车接口调用请求说明
15.我的收藏接口调用请求说明
16.加入购物车接口调用请求说明
17.移除购物车接口调用请求说明
18.收货地址接口调用请求说明
19.添加收货地址接口调用请求说明 
20.删除收货地址接口调用请求说明 
21.确认订单接口调用请求说明 
22.评价接口调用请求说明 
23.添加收藏接口调用请求说明
24.删除收藏接口调用请求说明
25.取消关注接口调用请求说明
26.用户登录接口调用请求说明
27.用户退出接口调用请求说明
28.用户注册接口调用请求说明
29.加入购物车商品属性选择接口调用请求说明
30.更新购物车接口调用请求说明
31.添加评价接口调用说明 
32.我的购物车编辑页面移至收藏接口说明
33.订单生成接口调用请求说明 
34.支付接口调用请求说明 
35.用户设置接口调用请求说明 
36.用户昵称接口调用请求说明 
37.用户手机号接口调用请求说明 
38.用户密码接口调用请求说明 

------------------------------接口说明---------------------------------
1.关注模块接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/brand/index
参数说明 
参数 	是否必须 	说明 
p 	是 	获取分页数据 
type	是	获取热卖(type=1)还是最新(type=2)选项
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
用户登录状态下：
{"list":[{"brand_id":"16","brand_name":"\u53cd\u53cd\u590d\u590d","brand_logo":"1450722371465135726.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d\u53cd\u590d","site_url":"http:\/\/","follow":"16","imgs":[{"goods_id":"17","goods_thumb":"images\/200905\/thumb_img\/17_thumb_G_1241969394587.jpg","keywords":"\u7389\u5668"},{"goods_id":"16","goods_thumb":"images\/200905\/thumb_img\/16_thumb_G_1241968949103.jpg","keywords":"\u548c\u98ce"},{"goods_id":"15","goods_thumb":"images\/200905\/thumb_img\/15_thumb_G_1242973362970.jpg","keywords":"\u5b9d\u77f3"}],"num":"6","fans":"1"},{"brand_id":"15","brand_name":"\u65b9\u6cd5","brand_logo":"1450722357739225827.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d","site_url":"http:\/\/","follow":null,"imgs":[{"goods_id":"43","goods_thumb":"images\/201601\/thumb_img\/43_thumb_G_1452122844236.jpg","keywords":"\u9ed1\u8272 \u84dd\u8272"},{"goods_id":"21","goods_thumb":"images\/200905\/thumb_img\/21_thumb_G_1242109298150.jpg","keywords":"2008\u5e7403\u6708 GSM,900,1800,1900,2100 \u76f4\u677f 1600\u4e07 240\u00d7400 \u50cf\u7d20 2007\u5e7412\u6708 200\u4e07\u6444\u50cf\u5934 \u9ed1\u8272"},{"goods_id":"20","goods_thumb":"images\/200905\/thumb_img\/20_thumb_G_1242106490058.jpg","keywords":"GSM \u76f4\u677f 40\u548c\u5f26 \u91d1\u5c5e\u6750\u8d28 2008\u5e7407\u6708 \u9ed1\u8272 GSM,900,1800,1900,2100"}],"num":"4","fans":"0"},{"brand_id":"13","brand_name":"tekd\u5305\u90ae","brand_logo":"1450722270984380930.jpg","brand_desc":"\u6700\u7f8e\u7684\u8bbe\u8ba1","site_url":"http:\/\/","follow":null,"imgs":[{"goods_id":"28","goods_thumb":"images\/200905\/thumb_img\/28_thumb_G_1241972976986.jpg","keywords":""},{"goods_id":"27","goods_thumb":"images\/200905\/thumb_img\/27_thumb_G_1241972894068.jpg","keywords":""},{"goods_id":"26","goods_thumb":"images\/200905\/thumb_img\/26_thumb_G_1241972789393.jpg","keywords":""}],"num":"3","fans":"0"}]}
用户没有登录状态下：
{"list":[{"brand_id":"16","brand_name":"\u53cd\u53cd\u590d\u590d","brand_logo":"1450722371465135726.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d\u53cd\u590d","site_url":"http:\/\/","sort_order":"50","is_show":"1","imgs":[{"goods_id":"17","goods_thumb":"images\/200905\/thumb_img\/17_thumb_G_1241969394587.jpg","keywords":"\u7389\u5668"},{"goods_id":"16","goods_thumb":"images\/200905\/thumb_img\/16_thumb_G_1241968949103.jpg","keywords":"\u548c\u98ce"},{"goods_id":"15","goods_thumb":"images\/200905\/thumb_img\/15_thumb_G_1242973362970.jpg","keywords":"\u5b9d\u77f3"}],"num":"6","fans":"1"},{"brand_id":"15","brand_name":"\u65b9\u6cd5","brand_logo":"1450722357739225827.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d","site_url":"http:\/\/","sort_order":"50","is_show":"1","imgs":[{"goods_id":"43","goods_thumb":"images\/201601\/thumb_img\/43_thumb_G_1452122844236.jpg","keywords":"\u9ed1\u8272 \u84dd\u8272"},{"goods_id":"21","goods_thumb":"images\/200905\/thumb_img\/21_thumb_G_1242109298150.jpg","keywords":"2008\u5e7403\u6708 GSM,900,1800,1900,2100 \u76f4\u677f 1600\u4e07 240\u00d7400 \u50cf\u7d20 2007\u5e7412\u6708 200\u4e07\u6444\u50cf\u5934 \u9ed1\u8272"},{"goods_id":"20","goods_thumb":"images\/200905\/thumb_img\/20_thumb_G_1242106490058.jpg","keywords":"GSM \u76f4\u677f 40\u548c\u5f26 \u91d1\u5c5e\u6750\u8d28 2008\u5e7407\u6708 \u9ed1\u8272 GSM,900,1800,1900,2100"}],"num":"4","fans":"0"},{"brand_id":"13","brand_name":"tekd\u5305\u90ae","brand_logo":"1450722270984380930.jpg","brand_desc":"\u6700\u7f8e\u7684\u8bbe\u8ba1","site_url":"http:\/\/","sort_order":"50","is_show":"1","imgs":[{"goods_id":"28","goods_thumb":"images\/200905\/thumb_img\/28_thumb_G_1241972976986.jpg","keywords":""},{"goods_id":"27","goods_thumb":"images\/200905\/thumb_img\/27_thumb_G_1241972894068.jpg","keywords":""},{"goods_id":"26","goods_thumb":"images\/200905\/thumb_img\/26_thumb_G_1241972789393.jpg","keywords":""}],"num":"3","fans":"0"}]}
参数 	说明 
brand_name	设计师名称
brand_logo	设计师头像 
brand_desc	设计师签名
imgs	设计师下商品
Imgs[goods_thumb]	商品图片
Imgs[keywords]	标签
num	作品数
fans	粉丝人数
follow	该用户是否关注此品牌（等于0没有关注，等于1已关注）

2.首页接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/index
参数说明 
参数 	是否必须 	说明 
P	必须	获取分页数据
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"goods":[{"goods_id":"38","goods_name":"\u4f5b\u73e0\u5728\u5fc3\u51e1\u6211\u7701\u5fc3","goods_thumb":"images\/201512\/thumb_img\/38_thumb_G_1450722575292.jpg","goods_desc":"<p>\u7684\u7684\u7684\u6de1\u6de1\u7684\u6de1\u6de1\u7684\u6de1\u6de1\u7684\u6de1\u6de1\u7684\u6de1\u6de1\u7684<\/p>","add_time":"2015-12-22"},{"goods_id":"37","goods_name":"\u7ea2\u5b9d\u77f3\u6212\u6307","goods_thumb":"images\/201512\/thumb_img\/37_thumb_G_1450720973861.jpg","goods_desc":"<p>\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1<\/p>","add_time":"2015-12-22"},{"goods_id":"36","goods_name":"\u4f5b\u73e0\u5728\u5fc3\u51e1\u6211\u7701\u5fc3","goods_thumb":"images\/201512\/thumb_img\/36_thumb_G_1450720823748.jpg","goods_desc":"<p>\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba\u4eba<\/p>","add_time":"2015-12-22"}],"imgs":[{"src":"data\/afficheimg\/20151223wuqufx.jpg","url":"http:\/\/"},{"src":"data\/afficheimg\/20151223bopbdj.png","url":"http:\/\/"},{"src":"data\/afficheimg\/20151223ugkpkf.jpg","url":"http:\/\/"},{"src":"data\/afficheimg\/20151223dpklxt.jpg","url":"http:\/\/"}]}}

参数 	说明 
goods_name	商品名称
goods_thumb	商品图片
goods_desc	商品简介
add_time	时间
Imgs[src]	轮播图片
Imgs[url]	轮播图片链接

3.添加关注接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/focus/add
参数说明 
参数 	是否必须 	说明 
brand_id 	是 	获取用户关注设计师id如12 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"code":0,"msg":"success"}}
参数 	说明 
0	关注成功
1	关注失败
2	用户没有登录
3	没有传brand_id
4	已经关注该品牌

4.显示关注接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/focus/index
参数说明 
参数 	是否必须 	说明 
p 	是 	获取分页数据 
返回说明 
用户没有关注品牌时返回：{"list":{"code":1,"msg":"fail"}}
正常情况下，会返回下述JSON数据包给调用者： 
{"list":[{"brand_name":"\u53cd\u53cd\u590d\u590d","brand_logo":"1450722371465135726.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d\u53cd\u590d","site_url":"http:\/\/","brand_id":"16","fans":"1"},{"brand_name":"Sarah\u5c0f\u9ec4\u9171","brand_logo":"1450722270984380930.jpg","brand_desc":"\u64c5\u957f\u8bbe\u8ba1\u6700\u771f\u5b9e\u7684\u81ea\u7136\u7eb9\u7406","site_url":"http:\/\/","brand_id":"12","fans":"2"},{"brand_name":"\u975e\u58a8\u8bbe\u8ba1","brand_logo":"1450812292718708267.jpg","brand_desc":"\u629b\u7269\u7ebf\u7684\u7f8e\u4e3d\u654c\u4e0d\u8fc7\u5730\u5e73\u7ebf","site_url":"http:\/\/www.nokia.com.cn\/","brand_id":"1","fans":"1"}]}
参数 	说明 
brand_name	设计师名称
brand_logo	设计师头像 
brand_desc	设计师签名
brand_id	设计师id（如12）
fans	粉丝数

5.商品详细信息接口调用请求说明
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/goods/index
参数说明 
参数 	是否必须 	说明 
type 	是 	获取点击的是参数、详情(1)，还是评论(2)
goods_id	是	获取商品id如38
返回说明 
正常情况下，会返回下述JSON数据包给调用者：
当type值为1返回json数据
{"list":{"goods_id":"38","goods_name":"\u4f5b\u73e0\u5728\u5fc3\u51e1\u6211\u7701\u5fc3","shop_price":"100.00","cat_id":"21","brand_id":"12","goods_desc":"<p>\u7684\u7684\u7684\u6de1\u6de1\u7684\u6de1\u6de1\u7684\u6de1\u6de1\u7684\u6de1\u6de1\u7684\u6de1\u6de1\u7684<\/p>","goods_type":"11","goods_number":"150","imgs":[{"img_url":"images\/201512\/goods_img\/38_P_1450722575181.jpg"},{"img_url":"images\/201512\/goods_img\/38_P_1450722575650.jpg"},{"img_url":"images\/201512\/goods_img\/38_P_1450722575928.jpg"},{"img_url":"images\/201512\/goods_img\/38_P_1450722575695.jpg"}],"brand":[{"brand_name":"Sarah\u5c0f\u9ec4\u9171","brand_logo":"1450722270984380930.jpg"}],"fans":"2","parameter":[{"name":"\u98ce\u683c","value":"\u5927\u65b9"},{"name":"\u54c1\u724c","value":"\u7fe1\u7fe0\u54c1\u724c"},{"name":"\u6750\u8d28","value":"\u7389\u77f3"},{"name":"\u4ef7\u683c\u533a\u95f4","value":"30000-50000"},{"name":"\u662f\u5426\u73b0\u8d27","value":"\u53ef\u7acb\u5373\u53d1\u8d27"},{"name":"\u8bd5\u7528\u6027\u522b","value":"\u5973\u6027"},{"name":"\u91d1\u5c5e\u6750\u8d28","value":"\u7389\u77f3"},{"name":"\u5c3a\u7801","value":"L"},{"name":"\u989c\u8272","value":"\u7eff\u8272"}],"type":[{"name":"\u989c\u8272","value":[{"attr_value":"\u7eff\u8272","id":"449"},{"attr_value":"\u7ea2\u8272","id":"447"},{"attr_value":"\u767d\u8272","id":"448"}]},{"name":"\u5c3a\u7801","value":[{"attr_value":"L","id":"446"},{"attr_value":"M","id":"445"},{"attr_value":"S","id":"444"}]}]}} 
当type值为2时返回json数据
{"list":{"goods_id":"37","goods_name":"\u7ea2\u5b9d\u77f3\u6212\u6307","shop_price":"300.00","cat_id":"18","brand_id":"1","goods_desc":"<p>\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1\u53d1<\/p>","imgs":[{"img_url":"images\/201512\/goods_img\/37_P_1450720973389.jpg"},{"img_url":"images\/201512\/goods_img\/37_P_1450720973774.jpg"},{"img_url":"images\/201512\/goods_img\/37_P_1450720973753.jpg"},{"img_url":"images\/201512\/goods_img\/37_P_1450720974906.jpg"},{"img_url":"images\/201512\/goods_img\/37_P_1450720974196.jpg"}],"brand":{"brand_name":"\u975e\u58a8\u8bbe\u8ba1","brand_logo":"1450812292718708267.jpg"},"discuss":[{"user_name":"\u96ea\u78a7","content":"\u5546\u54c1\u4e0d\u9519","comment_rank":"5","add_time":"2016-01-06","user_id":"7","alias":"Uploads\/2015-12-17\/5672cf0c25a2a.png","goods_info":"\u989c\u8272:\u7ea2\u8272 \u5c3a\u7801:S "},{"user_name":"\u96ea\u78a7","content":"\u96ea\u78a7\u8bc4\u4ef7\u4e0d\u9519","comment_rank":"4","add_time":"2015-12-23","user_id":"6","alias":"Uploads\/2015-12-17\/5672cf0c25a2a.png","goods_info":"\u989c\u8272:\u767d\u8272 \u5c3a\u7801:S "},{"user_name":"\u53ef\u4e50","content":"\u5f88\u597d\uff0c\u6211\u5f88\u559c\u6b22","comment_rank":"2","add_time":"2009-05-12","user_id":"1","alias":"","goods_info":"\u989c\u8272:\u7ea2\u8272 \u5c3a\u7801:S "}],"fans":"1"}}

当产品没有评论时discuss返回0

参数 	说明 
goods_name	商品名称
shop_price	商品价格
brand_desc	设计师签名
Imgs	商品轮播图 http://123.56.44.104:81/ibaoh/ images/201512/goods_img/38_P_1450722575181.jpg
brand[brand_name]	设计师名字
Brand[brand_logo]	设计师头像
goods_desc	商品详情
discuss	商品评论
discuss[user_name]	评论用户名
discuss[content]	评论内容
discuss[comment_rank]	评论星星个数
discuss[alias]	评论用户头像
discuss[goods_info]	评论下商品颜色/尺码（属性）
Parameter[name]	参数名称
Parameter[value]	参数属性
goods_number	商品库存数
type[name]	商品颜色/尺码
type[value][attr_value]	商品颜色/尺码对应属性值
type[value][id]	商品属性id
Goods_thumb	加入购物车弹出层商品缩略图



6.分类接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/category/index
参数说明 
参数 	是否必须 	说明 
p 	是 	获取分页数据 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":[{"cat_id":"22","cat_name":"\u65f6\u5c1a\u9ad8\u7aef\u6b3e","cat_desc":"1450814411932943251.png"},{"cat_id":"21","cat_name":"\u53e4\u5178\u8d35\u65cf\u98ce","cat_desc":"1450814411932943251.png"},{"cat_id":"20","cat_name":"\u7a33\u91cd\u5927\u6c14\u6b3e","cat_desc":"1450814411932943251.png"}]}
参数 	说明 
cat_name	分类名称
cat_desc	分类图片

7.部落接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/brand/index
参数说明 
参数 	是否必须 	说明 
p 	是 	获取分页数据 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":[{"brand_name":"\u53cd\u53cd\u590d\u590d","brand_logo":"1450722371465135726.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d\u53cd\u590d"},{"brand_name":"\u65b9\u6cd5","brand_logo":"1450722357739225827.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d"},{"brand_name":"tekd\u5305\u90ae","brand_logo":"","brand_desc":"\u6700\u7f8e\u7684\u8bbe\u8ba1"}]}
参数 	说明 
brand_name	设计师名称
brand_logo	设计师头像 
brand_desc	设计师签名

8.我模块的接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/User/index
参数说明 
参数 	是否必须 	说明 
无		 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"portrait":"Uploads\/2015-12-17\/5672cf0c25a2a.png","user_name":"wuqiang","wpay":"1","wsend":"1","wget":"0","wcomment":"0","cart":"0"}}

参数 	说明 
portrait	用户头像 http://123.56.44.104:81/ibaoh/Uploads/2015-12-17/5672cf0c25a2a.png
user_name	用户昵称
wpay	待发货
wsend	待收货
wcomment	待评论
cart	购物车数量

9.全部订单接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/order/index
参数说明 
参数 	是否必须 	说明 
p 	是 	获取分页数据 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":[{"order_id":"33","shipping_fee":"0.00","surplus":"3050.00","invoice_no":"20160122","type":3,"brand":[{"brand_logo":"1450812292718708267.jpg","brand_name":"\u975e\u58a8\u8bbe\u8ba1","goods":[{"goods_id":"37","goods_number":"2","goods_name":"\u7ea2\u5b9d\u77f3\u6212\u6307","goods_attr":"\u5c3a\u7801:S \u989c\u8272:\u767d\u8272 ","goods_thumb":"images\/201512\/thumb_img\/37_thumb_G_1450720973861.jpg"},{"goods_id":"37","goods_number":"8","goods_name":"\u7ea2\u5b9d\u77f3\u6212\u6307","goods_attr":"\u5c3a\u7801:M \u989c\u8272:\u767d\u8272 ","goods_thumb":"images\/201512\/thumb_img\/37_thumb_G_1450720973861.jpg"}]}]},{"order_id":"32","shipping_fee":"12.00","surplus":"3050.00","invoice_no":"","type":1,"brand":[{"brand_logo":"1450812292718708267.jpg","brand_name":"\u975e\u58a8\u8bbe\u8ba1","goods":[{"goods_id":"37","goods_number":"2","goods_name":"\u7ea2\u5b9d\u77f3\u6212\u6307","goods_attr":"\u5c3a\u7801:S \u989c\u8272:\u767d\u8272 ","goods_thumb":"images\/201512\/thumb_img\/37_thumb_G_1450720973861.jpg"},{"goods_id":"37","goods_number":"8","goods_name":"\u7ea2\u5b9d\u77f3\u6212\u6307","goods_attr":"\u5c3a\u7801:M \u989c\u8272:\u767d\u8272 ","goods_thumb":"images\/201512\/thumb_img\/37_thumb_G_1450720973861.jpg"}]}]},{"order_id":"24","shipping_fee":"15.00","surplus":"315.00","invoice_no":"","type":2,"brand":[{"brand_logo":"1450812292718708267.jpg","brand_name":"\u975e\u58a8\u8bbe\u8ba1","goods":[{"goods_id":"37","goods_number":"1","goods_name":"\u7ea2\u5b9d\u77f3\u6212\u6307","goods_attr":"\u5c3a\u7801:S \n\u989c\u8272:\u7ea2\u8272 \n","goods_thumb":"images\/201512\/thumb_img\/37_thumb_G_1450720973861.jpg"}]}]}]}


参数 	说明 
brand	商品信息
invoice_no	订单号  商品发货了才有 
没发货就为空 
order_id	订单id号
shipping_fee	快递费
surplus	总共支付的费用
type	订单类型
   1  表示未付款
   2  表示待发货
   3  表示待收货
   5  表示待评价
   其他待定，根据相应的
  类型显示相应的界面

10.待付款接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/order/wpay
参数说明 
参数 	是否必须 	说明 
p 	是 	获取分页数据 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":[{"brand_name":"\u53cd\u53cd\u590d\u590d","brand_logo":"1450722371465135726.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d\u53cd\u590d"},{"brand_name":"\u65b9\u6cd5","brand_logo":"1450722357739225827.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d"},{"brand_name":"tekd\u5305\u90ae","brand_logo":"","brand_desc":"\u6700\u7f8e\u7684\u8bbe\u8ba1"}]}
参数 	说明 
数据和显示全部订单一样的	只是少了type属性

11.待发货接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/order/wsend
参数说明 
参数 	是否必须 	说明 
p 	是 	获取分页数据 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":[{"brand_name":"\u53cd\u53cd\u590d\u590d","brand_logo":"1450722371465135726.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d\u53cd\u590d"},{"brand_name":"\u65b9\u6cd5","brand_logo":"1450722357739225827.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d"},{"brand_name":"tekd\u5305\u90ae","brand_logo":"","brand_desc":"\u6700\u7f8e\u7684\u8bbe\u8ba1"}]}
参数 	说明 
数据和显示全部订单一样的	只是少了type属性

12.待收货接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/order/wget/
参数说明 
参数 	是否必须 	说明 
p 	是 	获取分页数据 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":[{"brand_name":"\u53cd\u53cd\u590d\u590d","brand_logo":"1450722371465135726.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d\u53cd\u590d"},{"brand_name":"\u65b9\u6cd5","brand_logo":"1450722357739225827.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d"},{"brand_name":"tekd\u5305\u90ae","brand_logo":"","brand_desc":"\u6700\u7f8e\u7684\u8bbe\u8ba1"}]}
参数 	说明 
数据和显示全部订单一样的	只是少了type属性

13.退款售后接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/order/refund
参数说明 
参数 	是否必须 	说明 
p 	是 	获取分页数据 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":[{"brand_name":"\u53cd\u53cd\u590d\u590d","brand_logo":"1450722371465135726.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d\u53cd\u590d"},{"brand_name":"\u65b9\u6cd5","brand_logo":"1450722357739225827.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d"},{"brand_name":"tekd\u5305\u90ae","brand_logo":"","brand_desc":"\u6700\u7f8e\u7684\u8bbe\u8ba1"}]}
参数 	说明 
brand_name	设计师名称
brand_logo	设计师头像 
brand_desc	设计师签名

14.我的购物车接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/cart/index
参数说明 
参数 	是否必须 	说明 
无		 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"brand":{"1":{"img":"1450812292718708267.jpg","name":"\u975e\u58a8\u8bbe\u8ba1","goods":[{"goods_id":"42","goods_number":"2","goods_name":"dddd","goods_attr":"\u989c\u8272:\u7ea2\u8272 \u5c3a\u7801:M ","rec_id":"67","user_id":"7"},{"goods_id":"42","goods_number":"2","goods_name":"dddd","goods_attr":"\u989c\u8272:\u7ea2\u8272 \u5c3a\u7801:S ","rec_id":"68","user_id":"7"}]},"15":{"img":"1450722357739225827.jpg","name":"\u65b9\u6cd5","goods":{"2":{"goods_id":"43","goods_number":"6","goods_name":"\u94c2\u91d1\u94bb\u6212 \u4f60\u503c\u5f97\u62e5\u6709","goods_attr":"\u989c\u8272:\u9ed1\u8272 ","rec_id":"66","user_id":"7"}}}}}}

参数 	说明 
brand_name	设计师名称
brand_logo	设计师头像 
goods[goods_attr]	商品属性
goods[goods_id]	商品id
goods[goods_name]	商品名称
goods[goods_number]	商品数量
goods[rec_id]	购物车的中的id
goods[product_id]	产品id
goods[goods_thumb]	商品缩略图 如：
http://123.56.44.104:81/images/201512/thumb_img/37_thumb_G_1450720973861.jpg

15.我的收藏接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/collect/index
参数说明 
参数 	是否必须 	说明 
		
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
"list":[{"name":"\u8fd11\u4e2a\u6708","goods":[{"goods_id":"17","goods_name":"\u590f\u65b0N7","shop_price":"2300.00","goods_thumb":"images\/200905\/thumb_img\/17_thumb_G_1241969394587.jpg"}]},{"name":"\u8fd12\u4e2a\u6708","goods":[{"goods_id":"9","goods_name":"\u8bfa\u57fa\u4e9aE66","shop_price":"2298.00","goods_thumb":"images\/200905\/thumb_img\/9_thumb_G_1241511871555.jpg","is_on_sale":"1"}]}]}
参数 	说明 
name	收藏商品月份
goods[goods_id]	商品id(如37)
goods[goods_name]	商品名称
goods[shop_price]	商品价格
goods[goods_thumb]	商品缩略图
goods[is_on_sale]	商品是否失效(0失效，1没有失效)

16.加入购物车接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/cart/add
参数说明 
参数 	是否必须 	说明 
goods_id	是 	商品id 
attr_id	是	商品属性id
number	是	购买商品数量
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"code":0,"msg":"success"}}

{"list":{"code":1,"msg":"number not enough"}}
{"list":{"code":2,"msg":"no attr_id"}}
{"list":{"code":3,"msg":"fail"}}
{"list":{"code":5,"msg":"no login"}}


参数 	说明 
code	状态码
 0   添加成功
 1   库存不足
 2   缺少商品属性
 3   添加失败
 5   请登录
msg	消息 


17.移除购物车接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/cart/delete
参数说明 
参数 	是否必须 	说明 
rec_id	是 	购物车id 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":1}

参数 	说明 
0	删除失败
1	删除成功 

18.收货地址接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/address/index
参数说明 
参数 	是否必须 	说明 
	 	 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":[{"address_id":"14","consignee":"kele","mobile":"13234343434","sign_building":"1","addr":"\u5317\u4eac\u5317\u4eac\u5e02\u6d77\u6dc0\u533a\u671d\u9633\u533a\u7684\u671d\u9633\u533a\u671d\u9633"},{"address_id":"15","consignee":"kele","mobile":"13234343434","sign_building":"0","addr":"\u5317\u4eac\u5317\u4eac\u5e02\u6d77\u6dc0\u533a\u671d\u9633\u533a\u7684\u671d\u9633\u533a\u671d\u9633"},{"address_id":"16","consignee":"kele","mobile":"13234343434","sign_building":"0","addr":"\u5317\u4eac\u5317\u4eac\u5e02\u6d77\u6dc0\u533a\u671d\u9633\u533a\u7684\u671d\u9633\u533a\u671d\u9633"}]}
参数 	说明 
address_id	收获地址id(如16)
consignee	收获姓名
mobile	收获电话
addr	收获详细地址
sign_building	是否为默认地址(1默认)

19.添加收货地址接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/address/add
参数说明 
参数 	是否必须 	说明 
 	 	
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"code":0,"msg":"success"}}
参数 	说明 
0	添加地址成功
1	添加地址失败

20.删除收货地址接口调用请求说明
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/address/delete
参数说明 
参数 	是否必须 	说明 
 	 	
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"code":0,"msg":"success"}}
参数 	说明 
0	删除成功
1	删除失败

21.确认订单接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/flow/index
参数说明 
参数 	是否必须 	说明 
rec_id	是 	购物车中的商品记录id 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"address":{"consignee":"\u5f20\u5efa\u5f3a","address":"\u8be6\u7ec6\u5730\u5740","mobile":"18612034782"},"brand":{"1":{"brand_logo":"1450812292718708267.jpg","brand_name":"\u975e\u58a8\u8bbe\u8ba1","goods":[{"goods_id":"37","goods_number":"4","goods_name":"\u7ea2\u5b9d\u77f3\u6212\u6307","goods_attr":"\u5c3a\u7801:S \u989c\u8272:\u767d\u8272 ","rec_id":"76","product_id":"21","goods_thumb":"images\/201512\/thumb_img\/37_thumb_G_1450720973861.jpg"},{"goods_id":"42","goods_number":"2","goods_name":"dddd","goods_attr":"\u989c\u8272:\u7ea2\u8272 \u5c3a\u7801:M ","rec_id":"77","product_id":"28","goods_thumb":""}]}},"express":[{"shipping_name":"\u5feb\u9012","shipping_id":"8","base_fee":"12"}]}}

参数 	说明 
address[address]	收货人地址
address[consignee]	收货人姓名
address[mobile]	收货人手机号
brand	参照我的购物车字段
express[base_fee]	物流费用
express[shipping_id]	物流id
Express[shipping_name]	物流名称

22.评价接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/comment/index
参数说明 
参数 	是否必须 	说明 
p 	是 	获取分页数据 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":[{"comment_id":"12","content":"\u5546\u54c1\u975e\u5e38\u4e0d\u9519","id_value":"36","comment_rank":"5","add_time":"2016-01-12"},{"comment_id":"14","content":"\u5546\u54c1\u8d28\u91cf\u4e0d\u9519","id_value":"38","comment_rank":"4","add_time":"2016-01-12"}]}
参数 	说明 
comment_id	评价id
id_value	评价商品id
content	评价内容
comment_rank	评价等级
add_time	评价时间

23.添加收藏调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/collect/add
参数说明 
参数 	是否必须 	说明 
goods_id 	是 	获取收藏产品id 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"code":0,"msg":"success"}}

参数 	说明 
0	收藏成功
1	收藏失败
2	用户没有登录
3	没有传递必要参数goods_id
4	该商品已经收藏


24.删除收藏调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/collect/delete
参数说明 
参数 	是否必须 	说明 
goods_id 	是 	获取删除收藏的产品id
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"code":0,"msg":"success"}}
参数 	说明 
0	删除成功
1	删除失败

25.取消关注接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/focus/delete
参数说明 
参数 	是否必须 	说明 
Brand_id 	是 	获取被取消的设计师id
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"code":0,"msg":"success"}}
参数 	说明 
0	取消关注成功
1	取消关注失败


26.用户登录接口调用请求说明 
http请求方式: POST
http://123.56.44.104:81/ibaoh/index.php/user/login
参数说明 
参数 	是否必须 	说明 
name	是 	手机号 
password	是	密码
url	否	跳转的路径
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":[{"id":"7"},{"url":""}}

参数 	说明 
id	登录成功后返回用户id
url	跳转的url

27.用户退出接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/user/logout
参数说明 
参数 	是否必须 	说明 
无	 	 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":1}
参数 	说明 
list	退出

28.用户注册接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/user/register
参数说明 
参数 	是否必须 	说明 
p 	是 	获取分页数据 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":[{"brand_name":"\u53cd\u53cd\u590d\u590d","brand_logo":"1450722371465135726.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d\u53cd\u590d"},{"brand_name":"\u65b9\u6cd5","brand_logo":"1450722357739225827.jpg","brand_desc":"\u53cd\u53cd\u590d\u590d"},{"brand_name":"tekd\u5305\u90ae","brand_logo":"","brand_desc":"\u6700\u7f8e\u7684\u8bbe\u8ba1"}]}
参数 	说明 
brand_name	设计师名称
brand_logo	设计师头像 
brand_desc	设计师签名




29.加入购物车商品属性选择接口调用请求说明
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/cart/getInfo
参数说明 
参数 	是否必须 	说明 
goods_id	是 	商品的id 
attr_id	是	商品属性的id,多个属性用,分割
例如
多属性
http://123.56.44.104:81/ibaoh/index.php/cart/getInfo?goods_id=42&attr_id=412,460  
单属性 
http://123.56.44.104:81/ibaoh/index.php/cart/getInfo?goods_id=42&attr_id=412 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"number":"12","price":3020}}
]}
参数 	说明 
number	商品库存数
price	商品价格 
30.更新购物车商品属性选择接口调用请求说明
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/cart/edit
参数说明 
参数 	是否必须 	说明 
rec_id	是 	商品在购物车的id 
flag	是	标记
dec  减少
inc  增加
product_id	是	商品属性对应的id
例如
减1
http://123.56.44.104:81/ibaoh/index.php/cart/edit?rec_id=67&flag=dec&product_id=28
加1
http://123.56.44.104:81/ibaoh/index.php/cart/edit?rec_id=67&flag=inc&product_id=28 
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":1}修改成功
{"list":0}修改失败
{"list":{"code":5,"msg":"no login"}} 请登录


31.评价接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/comment/add
参数说明 
参数 	是否必须 	说明 
goods_id 	是 	获取评价商品id(如36)
comment_rank	是	评价等级（星星）
content	是	评价内容
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"code":0,"msg":"success"}}
参数 	说明 
0	评价成功
1	评价失败
2	没有选择评价等级(没有传递comment_rank参数)
3	没有填写评价内容（没有传递content参数）
4	没有传递goods_id参数


32.我的购物车编辑页面移至收藏接口说明
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/collect/moveto
参数说明 
参数 	是否必须 	说明 
goods_id 	是 	获取移至收藏的商品id(如42)
rec_id	是	获取购物车id (如30)

返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
{"list":{"code":0,"msg":"success"}}
参数 	说明 
0	购物车中商品移至收藏成功
1	购物车中商品移至收藏失败
3	没有传递goods_id即商品id
4	此用户已经收藏该商品
5	没有传递rec_id参数即购物车id



33.订单生成接口调用请求说明 
http请求方式: GET

http://123.56.44.104:81/ibaoh/index.php/flow/generate

参数说明 
参数 	是否必须 	说明 
address_id
	是 	收货人的地址id
shipping_id	是	物流的id
rec_id	是	购物车中的商品所在购物车的id
pay	是	支付方式  
     wxpay  表示微信支付
     alipay 表示支付宝支付  
例如 flow/generate?shipping_id=8&address_id=3&rec_id=111&pay=alipay
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
生成失败返回的参数
{"list":{"code":0,"msg":"success"}}
{"list":{"code":1,"msg":"no address"}}
{"list":{"code":2,"msg":"no goods"}}
{"list":{"code":4,"msg":"fail"}}
生成成功返回的参数
 {"list":{"id":"35","msg":"success"}}


参数 	说明 
0	评价成功
1	收获地址不正确
2	购物车中不存在商品
4	订单生成失败了
id	生成订单返回的id号,用来请求支付接口的



34.支付接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/pay
参数说明 
参数 	是否必须 	说明 
id
	是 	生成订单成功之后返回的id
例如 http://123.56.44.104:81/ibaoh/index.php/pay?id=35
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
获取订单失败返回的参数
{"list":{"code":0,"msg":"fail"}}
获取订单成功返回的参数
 {"list":{"code":1,"msg":"_input_charset=utf-8&body=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&notify_url=http%3A%2F%2F123.56.44.104%3A81%2F&out_trade_no=201601140439219237&partner=2088121613308005&payment_type=1&return_url=http%3A%2F%2F123.56.44.104%3A81%2F&seller_id=baohedingzhi%40163.com&service=mobile.securitypay.pay&subject=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&total_fee=117.00&sign=VL%2F%2FgMdEngQnhTZpufTqEPCC1R%2FTWI%2By1iv97FFDYeswZBrecP3LfiJcvuF%2FrmjyCoGnsQbzNrvJgWCVW%2BzF6RpDQD6QkUgOIyCqjpWI%2F3gw4MLk5B2aX3lqBE7pq4jpRq9hqxjwA43idQpzBMXjEpXTC4nLqGCvKR6Mgdi3t6Q%3D&sign_type=RSA"}}



参数 	说明 
code	获取订单
   0    失败
   1    成功  成功后返回订单msg消息是用来调取支付的请求的参数
msg	订单请求成功后获取这里面的数据，来进行支付操作

35.用户设置接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/member/index
参数说明 
参数 	是否必须 	说明 
id
	是 	生成订单成功之后返回的id
例如 http://123.56.44.104:81/ibaoh/index.php/member/index
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
获取订单失败返回的参数
{"list":{"code":0,"msg":"fail"}}
获取订单成功返回的参数
 {"list":{"code":1,"msg":"_input_charset=utf-8&body=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&notify_url=http%3A%2F%2F123.56.44.104%3A81%2F&out_trade_no=201601140439219237&partner=2088121613308005&payment_type=1&return_url=http%3A%2F%2F123.56.44.104%3A81%2F&seller_id=baohedingzhi%40163.com&service=mobile.securitypay.pay&subject=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&total_fee=117.00&sign=VL%2F%2FgMdEngQnhTZpufTqEPCC1R%2FTWI%2By1iv97FFDYeswZBrecP3LfiJcvuF%2FrmjyCoGnsQbzNrvJgWCVW%2BzF6RpDQD6QkUgOIyCqjpWI%2F3gw4MLk5B2aX3lqBE7pq4jpRq9hqxjwA43idQpzBMXjEpXTC4nLqGCvKR6Mgdi3t6Q%3D&sign_type=RSA"}}



参数 	说明 
code	获取订单
   0    失败
   1    成功  成功后返回订单msg消息是用来调取支付的请求的参数
msg	订单请求成功后获取这里面的数据，来进行支付操作

http请求方式: POST
http://123.56.44.104:81/ibaoh/index.php/member/index
参数说明 
参数 	是否必须 	说明 
id
	是 	生成订单成功之后返回的id
例如 http://123.56.44.104:81/ibaoh/index.php/member/index
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
获取订单失败返回的参数
{"list":{"code":0,"msg":"fail"}}
获取订单成功返回的参数
 {"list":{"code":1,"msg":"_input_charset=utf-8&body=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&notify_url=http%3A%2F%2F123.56.44.104%3A81%2F&out_trade_no=201601140439219237&partner=2088121613308005&payment_type=1&return_url=http%3A%2F%2F123.56.44.104%3A81%2F&seller_id=baohedingzhi%40163.com&service=mobile.securitypay.pay&subject=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&total_fee=117.00&sign=VL%2F%2FgMdEngQnhTZpufTqEPCC1R%2FTWI%2By1iv97FFDYeswZBrecP3LfiJcvuF%2FrmjyCoGnsQbzNrvJgWCVW%2BzF6RpDQD6QkUgOIyCqjpWI%2F3gw4MLk5B2aX3lqBE7pq4jpRq9hqxjwA43idQpzBMXjEpXTC4nLqGCvKR6Mgdi3t6Q%3D&sign_type=RSA"}}



参数 	说明 
code	获取订单
   0    失败
   1    成功  成功后返回订单msg消息是用来调取支付的请求的参数
msg	订单请求成功后获取这里面的数据，来进行支付操作

36.用户昵称接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/member/nickname
参数说明 
参数 	是否必须 	说明 
id
	是 	生成订单成功之后返回的id
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
获取订单失败返回的参数
{"list":{"code":0,"msg":"fail"}}
获取订单成功返回的参数
 {"list":{"code":1,"msg":"_input_charset=utf-8&body=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&notify_url=http%3A%2F%2F123.56.44.104%3A81%2F&out_trade_no=201601140439219237&partner=2088121613308005&payment_type=1&return_url=http%3A%2F%2F123.56.44.104%3A81%2F&seller_id=baohedingzhi%40163.com&service=mobile.securitypay.pay&subject=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&total_fee=117.00&sign=VL%2F%2FgMdEngQnhTZpufTqEPCC1R%2FTWI%2By1iv97FFDYeswZBrecP3LfiJcvuF%2FrmjyCoGnsQbzNrvJgWCVW%2BzF6RpDQD6QkUgOIyCqjpWI%2F3gw4MLk5B2aX3lqBE7pq4jpRq9hqxjwA43idQpzBMXjEpXTC4nLqGCvKR6Mgdi3t6Q%3D&sign_type=RSA"}}



参数 	说明 
code	获取订单
   0    失败
   1    成功  成功后返回订单msg消息是用来调取支付的请求的参数
msg	订单请求成功后获取这里面的数据，来进行支付操作

http请求方式: POST
http://123.56.44.104:81/ibaoh/index.php/member/nickname
参数说明 
参数 	是否必须 	说明 
id
	是 	生成订单成功之后返回的id
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
获取订单失败返回的参数
{"list":{"code":0,"msg":"fail"}}
获取订单成功返回的参数
 {"list":{"code":1,"msg":"_input_charset=utf-8&body=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&notify_url=http%3A%2F%2F123.56.44.104%3A81%2F&out_trade_no=201601140439219237&partner=2088121613308005&payment_type=1&return_url=http%3A%2F%2F123.56.44.104%3A81%2F&seller_id=baohedingzhi%40163.com&service=mobile.securitypay.pay&subject=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&total_fee=117.00&sign=VL%2F%2FgMdEngQnhTZpufTqEPCC1R%2FTWI%2By1iv97FFDYeswZBrecP3LfiJcvuF%2FrmjyCoGnsQbzNrvJgWCVW%2BzF6RpDQD6QkUgOIyCqjpWI%2F3gw4MLk5B2aX3lqBE7pq4jpRq9hqxjwA43idQpzBMXjEpXTC4nLqGCvKR6Mgdi3t6Q%3D&sign_type=RSA"}}



参数 	说明 
code	获取订单
   0    失败
   1    成功  成功后返回订单msg消息是用来调取支付的请求的参数
msg	订单请求成功后获取这里面的数据，来进行支付操作

37.用户手机号设置接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/member/phone
参数说明 
参数 	是否必须 	说明 
id
	是 	生成订单成功之后返回的id
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
获取订单失败返回的参数
{"list":{"code":0,"msg":"fail"}}
获取订单成功返回的参数
 {"list":{"code":1,"msg":"_input_charset=utf-8&body=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&notify_url=http%3A%2F%2F123.56.44.104%3A81%2F&out_trade_no=201601140439219237&partner=2088121613308005&payment_type=1&return_url=http%3A%2F%2F123.56.44.104%3A81%2F&seller_id=baohedingzhi%40163.com&service=mobile.securitypay.pay&subject=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&total_fee=117.00&sign=VL%2F%2FgMdEngQnhTZpufTqEPCC1R%2FTWI%2By1iv97FFDYeswZBrecP3LfiJcvuF%2FrmjyCoGnsQbzNrvJgWCVW%2BzF6RpDQD6QkUgOIyCqjpWI%2F3gw4MLk5B2aX3lqBE7pq4jpRq9hqxjwA43idQpzBMXjEpXTC4nLqGCvKR6Mgdi3t6Q%3D&sign_type=RSA"}}



参数 	说明 
code	获取订单
   0    失败
   1    成功  成功后返回订单msg消息是用来调取支付的请求的参数
msg	订单请求成功后获取这里面的数据，来进行支付操作

http请求方式: POST
http://123.56.44.104:81/ibaoh/index.php/member/phone
参数说明 
参数 	是否必须 	说明 
id
	是 	生成订单成功之后返回的id
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
获取订单失败返回的参数
{"list":{"code":0,"msg":"fail"}}
获取订单成功返回的参数
 {"list":{"code":1,"msg":"_input_charset=utf-8&body=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&notify_url=http%3A%2F%2F123.56.44.104%3A81%2F&out_trade_no=201601140439219237&partner=2088121613308005&payment_type=1&return_url=http%3A%2F%2F123.56.44.104%3A81%2F&seller_id=baohedingzhi%40163.com&service=mobile.securitypay.pay&subject=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&total_fee=117.00&sign=VL%2F%2FgMdEngQnhTZpufTqEPCC1R%2FTWI%2By1iv97FFDYeswZBrecP3LfiJcvuF%2FrmjyCoGnsQbzNrvJgWCVW%2BzF6RpDQD6QkUgOIyCqjpWI%2F3gw4MLk5B2aX3lqBE7pq4jpRq9hqxjwA43idQpzBMXjEpXTC4nLqGCvKR6Mgdi3t6Q%3D&sign_type=RSA"}}



参数 	说明 
code	获取订单
   0    失败
   1    成功  成功后返回订单msg消息是用来调取支付的请求的参数
msg	订单请求成功后获取这里面的数据，来进行支付操作

38.用户密码接口调用请求说明 
http请求方式: GET
http://123.56.44.104:81/ibaoh/index.php/member/password
参数说明 
参数 	是否必须 	说明 
id
	是 	生成订单成功之后返回的id
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
获取订单失败返回的参数
{"list":{"code":0,"msg":"fail"}}
获取订单成功返回的参数
 {"list":{"code":1,"msg":"_input_charset=utf-8&body=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&notify_url=http%3A%2F%2F123.56.44.104%3A81%2F&out_trade_no=201601140439219237&partner=2088121613308005&payment_type=1&return_url=http%3A%2F%2F123.56.44.104%3A81%2F&seller_id=baohedingzhi%40163.com&service=mobile.securitypay.pay&subject=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&total_fee=117.00&sign=VL%2F%2FgMdEngQnhTZpufTqEPCC1R%2FTWI%2By1iv97FFDYeswZBrecP3LfiJcvuF%2FrmjyCoGnsQbzNrvJgWCVW%2BzF6RpDQD6QkUgOIyCqjpWI%2F3gw4MLk5B2aX3lqBE7pq4jpRq9hqxjwA43idQpzBMXjEpXTC4nLqGCvKR6Mgdi3t6Q%3D&sign_type=RSA"}}



参数 	说明 
code	获取订单
   0    失败
   1    成功  成功后返回订单msg消息是用来调取支付的请求的参数
msg	订单请求成功后获取这里面的数据，来进行支付操作

http请求方式: POST
http://123.56.44.104:81/ibaoh/index.php/nickname
参数说明 
参数 	是否必须 	说明 
id
	是 	生成订单成功之后返回的id
返回说明 
正常情况下，会返回下述JSON数据包给调用者： 
获取订单失败返回的参数
{"list":{"code":0,"msg":"fail"}}
获取订单成功返回的参数
 {"list":{"code":1,"msg":"_input_charset=utf-8&body=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&notify_url=http%3A%2F%2F123.56.44.104%3A81%2F&out_trade_no=201601140439219237&partner=2088121613308005&payment_type=1&return_url=http%3A%2F%2F123.56.44.104%3A81%2F&seller_id=baohedingzhi%40163.com&service=mobile.securitypay.pay&subject=%E9%93%82%E9%87%91%E9%92%BB%E6%88%92+%E4%BD%A0%E5%80%BC%E5%BE%97%E6%8B%A5%E6%9C%89&total_fee=117.00&sign=VL%2F%2FgMdEngQnhTZpufTqEPCC1R%2FTWI%2By1iv97FFDYeswZBrecP3LfiJcvuF%2FrmjyCoGnsQbzNrvJgWCVW%2BzF6RpDQD6QkUgOIyCqjpWI%2F3gw4MLk5B2aX3lqBE7pq4jpRq9hqxjwA43idQpzBMXjEpXTC4nLqGCvKR6Mgdi3t6Q%3D&sign_type=RSA"}}



参数 	说明 
code	获取订单
   0    失败
   1    成功  成功后返回订单msg消息是用来调取支付的请求的参数
msg	订单请求成功后获取这里面的数据，来进行支付操作


