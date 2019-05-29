一 系统通用
1.1系统登录
请求地址	/login
请求方式	POST
请求参数	名称	类型	说明	备注
	account	String	账号	必填
	password	String	密码MD5加密传过来(小写字母)	必填
返回JSON	{"code":0,"data":{"expiryTime":1557804177334,"sessionKey":"098f6bcd4621d373cade4e832627b4f6"},"message":"请求成功","success":true}
1.2登出 (清理服务器会话缓存)
请求地址	/logout
请求方式	POST
请求参数	名称	类型	说明	备注

1.3文件上传
请求地址	/ file/upload
请求方式	POST
请求参数	名称	类型	说明	备注
返回JSON	{"code":0,"data":"39.98.53.2:3332/system/static/images/69739f0dec684d7f8e335ada887a5b1f_五月排班表最新.xlsx","message":"请求成功","success":true}
1.4获取爬虫站列表
请求地址	/commons/getSpiderList
请求方式	GET
请求参数	名称	类型	说明	备注
返回JSON	 code":0,"data":[ [{"key":1,"value":"offers"}]],"message":"请求成功","success":true}





1.5获取优惠券类型列表
请求地址	/commons/getCouponTypeList
请求方式	GET
请求参数	名称	类型	说明	备注
返回JSON	{"code":0,"data":[{"key":"CODE","value":"CODE"},{"key":"DEAL","value":"DEAL"}],"message":"请求成功","success":true}




1.6获取过期选项列表
请求地址	/commons/getExpiryList
请求方式	GET
请求参数	名称	类型	说明	备注
返回JSON	 {"code":0,"data":[{"key":0,"value":"全部"},{"key":1,"value":"已过期"},{"key":2,"value":"未过期"}],"message":"请求成功","success":true}


1.7获取爬虫分类列表
请求地址	/commons/getTypeList
请求方式	GET
请求参数	名称	类型	说明	备注
返回JSON	{"code":0,"data":[{"key":1,"value":"Clothing"},{"key":2,"value":"Cloth Diapers"} ],"message":"请求成功","success":true}



1.8获取是否有爬虫分类字典
请求地址	/commons/getHasSpiderTypeDict
请求方式	GET
请求参数	名称	类型	说明	备注
返回JSON	{"code":0,"data":[{"key":0,"value":"全部"},{"key":1,"value":"是"},{"key":2,"value":"否"}],"message":"请求成功","success":true}

1.9获取国家字典
请求地址	/commons/getCountryDict
请求方式	GET
请求参数	名称	类型	说明	备注
返回JSON	{"code":0,"data":[{"key":"US","value":"美国"}],"message":"请求成功","success":true}



1.10获取审核状态字典
请求地址	/commons/getApprovalDict
请求方式	GET
请求参数	名称	类型	说明	备注
返回JSON	{"code":0,"data":[{"key":"0","value":"全部"}],"message":"请求成功","success":true}
1.11获取信息是否完整字典
请求地址	/commons/getIsCompleteDict
请求方式	GET
请求参数	名称	类型	说明	备注
返回JSON	{"code":0,"data":[{"key":"0","value":"全部"}],"message":"请求成功","success":true}

1.12获取数据来源类型
请求地址	/commons/getCreateTypeDict
请求方式	GET
请求参数	名称	类型	说明	备注
返回JSON	





二 商家
2.1获取商家分页列表
请求地址	/store/getPage
请求方式	GET
请求参数	名称	类型	说明	备注
	search	String	查询关键字	
	spiderId	int	爬虫站点ID	接口
	country	String	国家	
	scrapyType	Int	爬虫分类ID	接口
	validCouponsCount	Int	有效优惠券数量	
	pageNumber	int	当前页码	
	pageSize	Int	页容量 	MAX 500
返回JSON	{"code":0,"data":{"beginIndex":0,"list":[{"couponUpdateTime":"2019-05-07","createTime":"2019-05-07","id":0,"logo":"http://www.xx.com","name":"TEST0","scrapySiteCount":100,"scrapyType":"123","siteUsedCount":100,"updateTime":null,"validCouponsCount":"109/200","website":null}],"pageNumber":1,"pageSize":10,"query":null,"totalCount":1,"totalPage":1},"message":"请求成功","success":true}




2.2商家编辑
请求地址	/ store /edit
请求方式	POST
请求参数	名称	类型	说明	备注
	id	Int	商家ID	必填
	name	String	商家名称	必填
	country	String	国家	必填
	logoUrl	String	商家logo图片	必填
返回JSON	




2.3商家审核
请求地址	/ store/verify
请求方式	POST
请求参数	名称	类型	说明	备注
	id	int	商家ID	必填
	approval	String	审核状态	0=待审核,1=合格,2=不合格
返回JSON	

2.4商家审核批量
请求地址	/ store/verifyBatch
请求方式	POST
请求参数	名称	类型	说明	备注
	validList	int[]	合格ID	
	invalidList	int[]	不合格ID	
返回JSON	








原始分类
获取分类列表
请求地址	/sourceType/getList
请求方式	
请求参数	名称	类型	说明	备注
返回JSON	{"manualList":[{"createTime":1558247409000,"id":765,"inType":"1","name":"TEST","updateTime":1558247409000}],"spiderList":[]}
manualList:人工
spiderList:爬虫

创建人工分类
请求地址	/ sourceType /create
请求方式	
请求参数	名称	类型	说明	备注
	name	String	名称	必填
返回JSON	
编辑人工分类
请求地址	/ sourceType /edit
请求方式	
请求参数	名称	类型	说明	备注
	id	int	ID	必填
	name	String	名称	必填
返回JSON	


删除人工分类
请求地址	/ sourceType /delete
请求方式	
请求参数	名称	类型	说明	备注
	id	int	ID	必填
返回JSON	




三优惠券
3.1获取优惠券分页列表
请求地址	/ coupon/getPage
请求方式	GET
请求参数	名称	类型	说明	备注
	scrapy	String	爬虫	
	storeId	int	商家ID	
	title	String	标题	
	type	String	类型	
	expired	int	是否过期	调接口传key
	pageNumber	int	当前页码	
	pageSize	Int	页容量 	MAX 500
返回JSON	{
  "code": 0,
  "data": {
    "list": [
      {
        "createTime": "",
        "description": "TODO",
        "expired": true,
        "expiryTime": "2019-02-24",
        "id": 1,
        "storeName": "Audible",
        "title": "TODO",
        "type": "DEAL"
      }
    ],
    "pageNumber": 1,
    "pageSize": 10,
    "totalCount": 198,
    "totalPage": 20
  },
  "message": "请求成功",
  "success": true
}


3.2根据商家获取优惠券列表
请求地址	/coupon/getListByStore
请求方式	GET
请求参数	名称	类型	说明	备注
	storeId	商家ID	商家Id	必填
返回JSON	 
{"code":0,"data":[{"createTime":"","description":null,"expired":false,"expiryTime":"2019-02-28","id":1,"storeName":null,"title":null,"type":"DEAL"}],"message":"请求成功","success":true}






3.5获取优惠券详情
请求地址	/coupon/getOne
请求方式	GET
请求参数	名称	类型	说明	备注
	couponId	Integer	优惠券ID	必填
返回JSON	{"code":"","couponType":"DEAL","expireAt":1551332808000,"finalWebsite":"https://www.ayr.com","id":149,"inType":"0","link":"https://www.offers.com/exit/outbound/offer_id/6507405/ld/offerstrip/c/merchant/a/index/vb/1626720539260618013/","name":"$30 off orders over $100","scrapy":"offers","storeId":185,"storeUrl":"https://www.ayr.com"}

3.6删除优惠券
请求地址	/coupon/delete
请求方式	
请求参数	名称	类型	说明	备注
	couponId	Integer	优惠券ID	必填
返回JSON	



四 展示(内部)站点管理
4.1获取站点列表
请求地址	/showSite/getList
请求方式	
请求参数	名称	类型	说明	备注
返回JSON	{"code":0,"data":[{"createTime":1558181638000,"createUser":1,"des":null,"id":1,"name":"展示站点1","updateTime":1558181642000,"updateUser":1},{"createTime":1558181652000,"createUser":1,"des":null,"id":2,"name":"展示站点2","updateTime":1558181656000,"updateUser":1}],"message":"请求成功","success":true}




4.2 添加站点分类
请求地址	/showSiteType/create
请求方式	
请求参数	名称	类型	说明	备注
	name	String	名称	必填
	level	int	等级	必填
	pid	int	    上级ID	level>1必填
	outSiteId	int	站点ID	必填
返回JSON	





4.2 修改站点分类
请求地址	/showSiteType/edit
请求方式	
请求参数	名称	类型	说明	备注
	id	int	ID	必填
	name	String	名称	必填
返回JSON	




4.3 删除站点分类
请求地址	/showSiteType/delete
请求方式	
请求参数	名称	类型	说明	备注
	id	int	分类ID	必填
返回JSON	
4.4 获取站点分类树
请求地址	/showSiteType/getTree
请求方式	
请求参数	名称	类型	说明	备注
	siteId	int	站点ID	必填
返回JSON	{"childList":[{"childList":[{"id":3,"level":2,"name":"TEST2_1","pid":1}],"id":1,"level":1,"name":"TEST1_1","pid":0},{"childList":[],"id":2,"level":1,"name":"TEST1_2","pid":0}],"id":0,"level":0,"name":"ROOT","pid":0}



4.5 添加展示站点分类和原始分类映射
请求地址	/showSiteType/addTypeMap
请求方式	
请求参数	名称	类型	说明	备注
	siteId	int	站点ID	必填
	siteTypeId	int	展示分类ID(最下级)	必填
	sourceTypeIdList	array:int[]	原始分类数组	
返回JSON	



4.6 获取当前展示站点下可操作原始分类列表
请求地址	/showSiteType/getSourceTypeList
请求方式	
请求参数	名称	类型	说明	备注
	siteId	int	展示站点ID	必填
	siteTypeId	int	展示分类ID(最下级)	必填
返回JSON	



4.7 获取当前展示站点下的优惠券列表
请求地址	/showSiteCoupon /getCouponPage
请求方式	
请求参数	名称	类型	说明	备注
	siteId	int	展示站点ID	必填
	search	String	查询关键字	
	couponType	String	优惠券类型	1.5获取优惠券类型列表

	expiry	String	是否过期	1.6获取过期选项列表

	cteateType	String	创建类型	1.12获取数据来源类型

	state	String	审核状态	1.10获取审核状态字典

返回JSON	



4.8 编辑优惠卷
请求地址	/showSiteCoupon /edit
请求方式	
请求参数	名称	类型	说明	备注
	id	int	优惠券ID	必填
	mapId	int	优惠券扩展ID	必填
	currentTile	String	当前标题	
	description	String	描述	
	code	String	优惠码	
	expriyTime	String	过期时间	
	isPass	String	审核通过	see 1.10获取审核状态字典

返回JSON	



人工创建优惠券
请求地址	/coupon/create
请求方式	POST
请求参数	名称	类型	说明	备注
	storeId	int	商家Id	必填
	siteId	int	当前展示站点ID	必填
	isPass	String	是否验证通过	1.10获取审核状态字典 

	name	String	名称	
	code	String	优惠券码	
	expireAt	String	过期时间	(yyyy-MM-dd)
	couponype	String	优惠券类型	1.5获取优惠券类型列表

	title	String	标题	
	des	String	描述	
返回JSON	

4.9 删除优惠卷
请求地址	/showSiteCoupon /delete
请求方式	
请求参数	名称	类型	说明	备注
	id	int	优惠券ID	必填
	mapId	int	优惠券扩展ID	必填
返回JSON	
5.0 热门商家增加
请求地址	/storeAudit/updateHotSort
请求方式	
请求参数	名称	类型	说明	备注
	id	int	商家与站点关系Id	必填
	hotSort	int	排名	必填
返回JSON	

5.1 热门商家删除
请求地址	/storeAudit/deleteHotSort
请求方式	
请求参数	名称	类型	说明	备注
	id	int	商家与站点关系Id	必填
返回JSON	
5.2推荐商家增加
请求地址	/storeAudit/updateAdviseSort
请求方式	
请求参数	名称	类型	说明	备注
	id	int	商家与站点关系Id	必填
	adviseSort	int	排名	必填
返回JSON	
5.3 推荐商家删除
请求地址	/storeAudit/deleteAdviseSort
请求方式	
请求参数	名称	类型	说明	备注
	id	int	商家与站点关系Id	必填
返回JSON	
5.4热门优惠卷增加
请求地址	/storeAudit/updateCouponHotSort
请求方式	
请求参数	名称	类型	说明	备注
	id	int	优惠卷与站点关系Id	必填
	hotsort	int	排名	必填
返回JSON	
5.5 热门优惠卷删除
请求地址	/storeAudit/deleteCouponHotSort
请求方式	
请求参数	名称	类型	说明	备注
	id	int	优惠卷与站点关系Id	必填
返回JSON	


5.6推荐优惠卷增加
请求地址	/storeAudit/updateCouponAdviseSort
请求方式	
请求参数	名称	类型	说明	备注
	id	int	优惠卷与站点关系Id	必填
	adviseSort	int	排名	必填
返回JSON	
5.7 推荐优惠卷删除
请求地址	/storeAudit/deleteCouponAdviseSort
请求方式	
请求参数	名称	类型	说明	备注
	id	int	优惠卷与站点关系Id	必填
返回JSON	








5.8热门商家查询
请求地址	/storeAudit/getHotStroreList
请求方式	POST
请求参数	名称	类型	说明	备注
	outId	Int	外站站点ID	必填
				
JSON 示例	
返回JSON	[{"adviseSort":0,"createTime":1558846929000,"hotSort":0,"id":12,"outId":1,"showName":"MyBatua","storeId":8792,"updateTime":1558850140000}]
说明：showName为商家在加入站点后显示名称
outId 为外站ID
storeId 为家商ID
5.8推荐商家查询
请求地址	/storeAudit/getAdviseStroreList
请求方式	POST
请求参数	名称	类型	说明	备注
	outId	Int	外站站点ID	必填
				
JSON 示例	
返回JSON	{
"list":[
1.{
"adviseSort":0,
"createTime":1558846929000,
"hotSort":0,
"id":12,
"outId":1,
"showName":"MyBatua",
"storeId":8792,
"updateTime":1558850140000
}
],
"pageNumber":0,
"pageSize":0,
"totalCount":1,
"totalPage":0
}说明：showName为商家在加入站点后显示名称
outId 为外站ID
storeId 为家商ID
5.9热门优惠卷查询
请求地址	/storeAudit/getHotCouponList
请求方式	POST
请求参数	名称	类型	说明	备注
	outSiteId	Int	外站站点ID	必填
				
JSON 示例	
返回JSON	{
"list":[
1.{
"adviseSort":0,
"couponId":3588,
"createTime":1558850063000,
"hotSort":0,
"id":2,
"outSiteId":1,
"storeId":8783,
"storeName":"Nashville Wraps",
"title":"Get Up To % Off [keyword]",
"updateTime":1558853957000
}
],
"pageNumber":0,
"pageSize":0,
"totalCount":1,
"totalPage":0
}
说明：storeName为商家在加入站点后显示名称
outId 为外站ID
storeId 为家商ID
title    优惠卷标题
6.0推荐优惠卷查询
请求地址	/storeAudit/getAdviseCouponList
请求方式	POST
请求参数	名称	类型	说明	备注
	outSiteId	Int	外站站点ID	必填
				
JSON 示例	
返回JSON	{
"list":[
1.{
"adviseSort":0,
"couponId":3588,
"createTime":1558850063000,
"hotSort":0,
"id":2,
"outSiteId":1,
"storeId":8783,
"storeName":"Nashville Wraps",
"title":"Get Up To % Off [keyword]",
"updateTime":1558853957000
}
],
"pageNumber":0,
"pageSize":0,
"totalCount":1,
"totalPage":0
}
说明：storeName为商家在加入站点后显示名称
outId 为外站ID
storeId 为家商ID
title    优惠卷标题

6.1热门商家前10查询
请求地址	/storeAudit/getTopHotStroreList
请求方式	POST
请求参数	名称	类型	说明	备注
	outId	Int	外站站点ID	必填
				
JSON 示例	
返回JSON	[{"adviseSort":0,"createTime":1558846929000,"hotSort":0,"id":12,"outId":1,"showName":"MyBatua","storeId":8792,"updateTime":1558850140000}]
说明：showName为商家在加入站点后显示名称
outId 为外站ID
storeId 为家商ID
6.2推荐商家前10查询
请求地址	/storeAudit/getTopAdviseStroreList
请求方式	POST
请求参数	名称	类型	说明	备注
	outId	Int	外站站点ID	必填
				
JSON 示例	
返回JSON	{"adviseSort":0,"createTime":1558846929000,"hotSort":0,"id":12,"outId":1,"showName":"MyBatua","storeId":8792,"updateTime":1558850140000}]
说明：showName为商家在加入站点后显示名称
outId 为外站ID
storeId 为家商ID
6.3热门优惠卷前10查询
请求地址	/storeAudit/getTopHotCouponList
请求方式	POST
请求参数	名称	类型	说明	备注
	outSiteId	Int	外站站点ID	必填
				
JSON 示例	
返回JSON	[{"adviseSort":0,"couponId":3588,"createTime":1558850063000,"hotSort":0,"id":2,"outSiteId":1,"storeId":8783,"storeName":"Nashville Wraps","title":"Get Up To % Off [keyword]","updateTime":1558853957000}]
说明：storeName为商家在加入站点后显示名称
outId 为外站ID
storeId 为家商ID
title    优惠卷标题
6.4推荐优惠卷前10查询
请求地址	/storeAudit/getTopAdviseCouponList
请求方式	POST
请求参数	名称	类型	说明	备注
	outSiteId	Int	外站站点ID	必填
				
JSON 示例	
返回JSON	[{"adviseSort":0,"couponId":3588,"createTime":1558850063000,"hotSort":0,"id":2,"outSiteId":1,"storeId":8783,"storeName":"Nashville Wraps","title":"Get Up To % Off [keyword]","updateTime":1558853957000}]
说明：storeName为商家在加入站点后显示名称
outId 为外站ID
storeId 为家商ID
title    优惠卷标题
6.5站点2 
6.5.1商家查询
请求地址	/showSiteTwo/getTwoList
请求方式	POST
请求参数	名称	类型	说明	备注
	siteId	Int	外站站点ID	必填
	country	String	国家	
	typeId	int	商家分类	
	mark	String	标签	
	range	int 	有效优惠卷范围	
	startTime	String	开始时间	
	endTime	String	结束时间	
	search	String	关键字	
	storeType	String	商家类型	
JSON 示例	
返回JSON	{
"code":0,
"data":{
o"list":[
1.{
"addTime":"2019-05-23 00:00:00.0",
"endTime":null,
"id":8794,
"logo":"https://sgi.o70.flbffffff.png",
"outSiteId":16,
"scrapyCount":1,
"scrapyList":["offer"],
"showCount":"0/0",
"storeName":"Creative Recreation",
"storeType":null,
"toalCount":0,
"typeId":"5915",
"typeName":"Shoes",
"validCount":0,
"webSite":"https://www.cr8rec.com"
}
o],
o"pageNumber":0,
o"pageSize":0,
o"totalCount":13,
o"totalPage":0
},
"message":"请求成功",
"success":true
}说明：storeName:商家名称
webSite: 官网
Logo:为家商logo
scrapyCount:爬虫数
scrapyList：爬虫集合
typeName:商家分类
addTime：加入时间
endTime：最后爬取时间
showCount：有效优惠卷
addTime:加入时间
endTime：结束时间
id:商家id
6.5.2商家编辑

请求地址	/showSiteTwo/updateSiteStore
请求方式	POST
请求参数	名称	类型	说明	备注
	outId	Int	外站ID	必填
	country	String	国家	
	showName	String	商家名	
	keywords	String	keywords	
	title	String	标题	
	storeDes	String	商家介绍	
	adAddress	String	广告地址	
	couponCount	int	优惠卷点击数	
	storeCount	int	商家点击数	
	isManual	String	是否只显示人工增加优惠券	
	headerDes	String	description	
	storeType	String	商家分类	
JSON 示例	
返回JSON	


6.5.3商家删除

请求地址	/showSiteTwo/deleteSiteStore
请求方式	POST
请求参数	名称	类型	说明	备注
	outId	Int	外站ID	必填
	storeId	String	商家ID	
JSON 示例	
返回JSON	

6.5.4查看商家优惠卷

请求地址	/showSiteTwo/ getCouponList
请求方式	POST
请求参数	名称	类型	说明	备注
	outId	Int	外站ID	必填
	storeId	String	商家ID	
JSON 示例	
返回JSON	{
"code":0,
"data":{
o"list":[
1.{
"code":"",
"couponType":"DEAL",
"createTime":1558754798000,
"createUser":null,
"des":null,
"expireAt":1558593274000,
"finalWebsite":"https://www.offers.com",
"id":1392,
"inSiteId":null,
"inType":"0",
"index":0,
"isPass":"0",
"link":"https://www.offers.com/exit/outbound/offer_id/4010182/ld/offerstrip/c/null/a/null/vb/1634333700191028423/",
"name":"Up to 50% off Sale items",
"outSiteId":null,
"scrapy":"offer",
"siteId":0,
"siteUrl":"https://www.offers.com/",
"storeId":8783,
"storeNameCrc":null,
"storeUrl":"https://www.offers.com",
"storeWebsite":null,
"storeWebsiteCrc":null,
"title":"50% Off On Your Everyting Purchase",
"updateTime":null,
"updateUser":null
}
o],
o"pageNumber":0,
o"pageSize":0,
o"totalCount":124,
o"totalPage":0
},
"message":"请求成功",
"success":true
} 
说明：code 编码
     name：优惠卷名
couponType:优惠卷炻
totalCount总条数
pageSize每页大小
totalPage总页数




6.5.5查看商家最新优惠卷

请求地址	/showSiteTwo/ getNewCouponList
请求方式	POST
请求参数	名称	类型	说明	备注
	outId	Int	外站ID	必填
	storeId	String	商家ID	
JSON 示例	
返回JSON	{
"list":[
1.{
"code":"",
"couponType":"DEAL",
"createTime":1558754766000,
"expireAt":1558856163000,
"finalWebsite":"https://www.offers.com",
"id":1332,
"inType":"0",
"index":0,
"isPass":"1",
"link":"https://www.offers.com/exit/outbound/offer_id/5732694/ld/offerstrip/c/null/a/null/vb/1634333692025767680/",
"name":"Tote Bags starting at $65",
"scrapy":"offer",
"siteId":0,
"siteUrl":"https://www.offers.com/",
"storeId":8783,
"storeUrl":"https://www.offers.com",
"title":"Tote Bags starting at $65"
}
],
"pageNumber":0,
"pageSize":0,
"totalCount":124,
"totalPage":0
}

说明：code 编码
     name：优惠卷名
couponType:优惠卷炻
totalCount总条数
pageSize每页大小
totalPage总页数



6.5.6查看商家类型

请求地址	/showSiteTwo/ getStoreSort
请求方式	POST
请求参数	名称	类型	说明	备注
	outId	Int	外站ID	必填
	storeId	String	商家ID	
JSON 示例	
返回JSON	结果输出
[
1.{
o"createTime":1558756418000,
o"id":27,
o"level":2,
o"name":"飞机",
o"outSiteId":1,
o"pid":26,
o"updateTime":1558756418000
},
2.{
o"createTime":1558756423000,
o"id":28,
o"level":2,
o"name":"大炮",
o"outSiteId":1,
o"pid":26,
o"updateTime":1558756423000
},
3.{
o"createTime":1558957899000,
o"id":32,
o"level":2,
o"name":"TEST2_1",
o"outSiteId":1,
o"pid":1,
o"updateTime":1558957899000
}
]











五 商家审核
获取商家分页列表
请求地址	/store/getPage
请求方式	GET
请求参数	名称	类型	说明	备注
	search	String	查询关键字	
	spiderId	int	爬虫站点ID	接口
	country	String	国家	
	validCouponsCount	Int	有效优惠券数量	
	pageNumber	int	当前页码	
	pageSize	Int	页容量 	MAX 100
	siteId	int	在展示站点id(排除)	必填
	isComplete	String	信息是否完整	接口
	approval	String	审核状态	接口
返回JSON	{"code":0,"data":{"beginIndex":0,"list":[{"couponUpdateTime":"2019-05-07","createTime":"2019-05-07","id":0,"logo":"http://www.xx.com","name":"TEST0","scrapySiteCount":100,"scrapyType":"123","siteUsedCount":100,"updateTime":null,"validCouponsCount":"109/200","website":null}],"pageNumber":1,"pageSize":10,"query":null,"totalCount":1,"totalPage":1},"message":"请求成功","success":true}

5.1商家加入站点
请求地址	/showSite/addStoreToSite
请求方式	POST
请求参数	名称	类型	说明	备注
	siteId	Int	站点ID	必填
	storeId	int	商家ID	必填
JSON 示例	{‘siteId’:1,’storeId’:1}
返回JSON	

5.2商家加入站点(批量)
请求地址	/showSite/addStoreToSiteBatch
请求方式	POST
请求参数	名称	类型	说明	备注
	siteId	Int	站点ID	必填
	storeId	int	商家ID	必填
JSON 示例	[{‘siteId’:1,’storeId’:1}]
返回JSON	
5.2商家移出站点
请求地址	/showSite/deleteStoreToSite
请求方式	POST
请求参数	名称	类型	说明	备注
	siteId	Int	站点ID	必填
	storeId	int	商家ID	必填
JSON 示例	{‘siteId’:1,’storeId’:1}
返回JSON	


5.2商家移出站点
请求地址	/showSite/deleteStoreToSite
请求方式	POST
请求参数	名称	类型	说明	备注
	siteId	Int	站点ID	必填
	storeId	int	商家ID	必填
JSON 示例	{‘siteId’:1,’storeId’:1}
返回JSON	
