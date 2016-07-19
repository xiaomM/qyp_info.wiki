穷游派公共信息内容

***

* 后端git地址： https://github.com/nothingismao/qyp-service.git
* 前段git地址：https://github.com/datou0412/qyp-portal
* 服务器登录办法 ssh 182.92.105.100 -l qyp_pub
* 服务器mysql mysql -u root -p
* 服务器mysql mongo 182.92.105.100
* http://www.qiongyoupai.com:3002/
* 后台服务启动/home/qyp_pub/qyp-service/start.sh


***
* 1.0版本demo地址：https://modao.cc/app/9efce55c084d0d9edd48c751f9a1ea1b5630a34f

***

0.1版本存在的问题：
* 新建活动页面 http://www.qiongyoupai.com:3002/activity/new   
* 自愿参加活动职务list 改为： 号召报名者参与的项目列表    
* 上车点 提示：每个上车点的时间怎么加上去    
* 活动图片：这一项可以不需要了，因为下面有活动说明    
* 活动说明：这里面复制粘贴时最好能保持word文档里的字体颜色，排版等，现在aliway就可以做到，前几年也不行。              
* 另外活动说明里面添加图片比较麻烦，一张张上传再转为URL。
* 还有是图片的大小最好有个默认值，且比较大，可以对比我们的照片和aliway的照片 http://www.qiongyoupai.com:3002/activity/4/detail?spm=0.0.0.0.ovhema
*  和https://www.aliway.com/read.php?spm=0.0.0.0.Motcog&fid=107&tid=322483
*    
* 收集用户邮箱时：需提醒用常用邮箱，因为有邮件通知。这次很多QQ\163的邮箱，用户收到了都没有查看。 
* 报名页面：需加个提醒，替他人报名需要报多次              
* 报名卡死的问题，应该解决了吧。          
* “我要报名”几个字要居中放大，要显目。有人反馈找不到。 
* 差一个审批页面 
* 差一个总结页面或者叫做历史活动页面 
* 数据库里没有存上车点？ 
* 没有取消报名机制 
* member表的email字段长度25字符不够，我已经修改了。