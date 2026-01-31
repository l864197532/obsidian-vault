目前的对应关系：https://docs.qq.com/sheet/DZXJyZFZxTllpa3JK?tab=BB08J2
每次要新增终端时，需要知道终端的卡号，可以登录https://eims.bds100.com/login?code=9gxj3q9 
用户名：BD3  密码：1qaz2wsx
进行查看。
具体步骤：
① user表中选择一个用户，tb_user_imei中创建一条记录
② user_detail中创建一条记录，leader_uid可以选择自己
③mission_organization 中 选择一个专项，mission_org_user_rel中创建专项和用户的绑定关系
④mission_organization_history 中 选择一个专项，mission_org_user_rel_history中创建专项和用户的绑定关系