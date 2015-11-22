# 返回值

* 所有返回值格式都统一为：**{success:true|false, msg:’message’,data:obj}**

* 含义
    * **success** 表示接口调用成功或失败
    * **msg** 表示返回的系统信息
    * **data** 表示返回的数据，可能是单个对象或者数组，视约定而定。

**注：下文列表的返回值指的是data部分的内容**


# 对象列表

* 医生|护士(**doctor**)

    	{
        	id: ID,
        	name: 姓名
        	username: 用户名,
        	password: 密码,
        	nurse_name: 护士名,
        	nurse_id: 护士ID,
        	hospital:  医院,
        	type: 账户类型 [doctor|nurse]
        	wx_id: 微信ID,
        	title: 头衔,
        	avatar: 头像
        	status: 是否可用[t|f]
    	});



* 病人信息(**sick**)

    	{
        	id: ID,
        	name:姓名,
        	age: 年龄,
        	gender: 性别[男|女]
        	username: 用户名,
        	password: 密码, 
        	bed_id: 床号,
        	doctor_name: 医生名字,
        	nurse_name: 护士名字,
        	doctor_id: 医生ID, 
        	nurse_id: 护士ID，
        	qr_code: 床头卡,
        	care_level: 护理级别,
        	operate_type: 手术类型,
        	in_day: 入院时间,
        	out_day: 出院时间,
        	wx_id: 微信ID,
        	status: 是否可用[t|f],
        	drug_s: 推荐药数量,
        	drug_f: 禁忌药数量
    	}


* 病人用药(**sickdrug**)

    	{
        	sick_id: 药物ID,
        	drug_name: 药物名称,
        	drug_type: 药物分类,
        	type: 用药建议,//s-建议 f-禁忌 c-慎用
        	drug_reason: 用药理由
    	}



* 病人量表信息(**sickstatus**)

    	{
            sick_id: 病人ID
            table_type: 表格类型
            value: 表格
            score:总得分
            level:级别
    	}


* 量表(**checktable**)

    	{
        	table_type: 量表类型,
        	value: 量表
    	}


* 查房信息(**sickcheck**)

    	{
        	sick_id: 病人ID,
        	doctor_id: 医生ID,
        	day:日期,
        	description: 描述,
        	title: 标题,
        	pics: 图片[数组]
    	}



* 病人回访(**sickreview**)

        {
        	sick_id: 病人ID,
        	doctor_id: 医生ID,
        	day:日期,
        	description: 描述,
        	title: 标题,
        	pics: 图片[数组]
        }


* 消息(**message**)

    	{
        	session_id: 会话ID,
        	day: 日期,
        	title: 标题,
        	content: 内容,
        	pics: 图片,
        	speaker: 姓名,
        	speaker_id: ID
    	}


* 会话(**message_session**)


        {
        	day: 时间,
        	status: 会话状态,//d-- 删除 n-- 正常
        	doctor_id: 医生ID,
        	sick_id: 病人ID,
        	message: 病人的问题(message格式)
        }        
        
* 医院(**hospital**) 
     
        {
           name:医院名
        }
     
* 医院医生(**hospital_doctor**)
    
        {
           name:医院名，
           area:病区,
           room:科室,
           doctor_id:医生id，
           doctor_name:医生名
        }

* 量表结构
       
        {
           title:量表标题，
           summary:量表摘要,
           items:[{
               title:单项标题（必须有）,
               summary:单项描述（如果有）, 
               type:radio|checkbox|input（类型，对应选择，是非，输入）, 
               keys:[{key:键名,value:值},{key:键名,value:值},...]（如果是输入则为空，如果是选择但是不计分，则value为空，如果计分，则value存放的是key对应的值, 
               value:[key,key,key](用户选择的key的数组，如果是text类型，则为字符串),
               scored:true|false(是否计算分数),
               checkedStyle:none|dot|custom, //选中后显示的类型，默认为none, 需要显示点的用dot，以后如果还有更奇怪的规则可以传入一个key:value的规则表.
               ratio:1 //算分系数
               min:0//最小值（如果没有就不要设置该字段)
               max:0//最大值 (如果没有就不要设置该字段)
           },...]
        }

# 接口列表

|请求类型|	路径|	参数|	返回值|	说明|
|------ |------ |-------|--------|------|
|Post	|/user/login	|username,password,type[doctor/sick],wx_id|sick/doctor|登录|
|Get|sick/doctor|sick_id|doctor	|获取某个病人的医生信息|
|Post	|/user/reg	|name,username,password,doctor_id,bed_no,wx_id	|sick	|注册|
|Get	|/doctor/out_sicks	doctor_id	|list[sick]|	待随访病人|
|Get	|/doctor/sicks	|doctor_id|list[sick]|所有病人|
|Post	|/doctor/check	|sick_id, doctor_id, description|redirect|查房|
|Post	|/doctor/out_check	|sick_id, doctor_id, description|redirect|随访|
|Get	|/sick/sickstatus	|table_type, sick_id|sickstatus|用户某张量表信息|
|Get	|/sick/sickscore	|sick_id|{hss:xx,rapt:xx,caprini:xx}|用户某张量表信息|
|Post	|/sick/savestatus	|table_type, sick_id, table|sickstatus|保存的结果|
|Get	|/doctor/hospital	|无|list[hospital]|所有医院|
|Get	|/doctor/hospitalDoctor	|name|list[hospital_doctor]|医院内医生信息|
|Get	|/doctor/sickrequest	|无|list[sick_request]|申请该医生的病患列表|
|Get	|/doctor/acceptsick	|id, accept|空|是否接受病患，accept为true则接受，否则不接受|
|Get	|/sick/info|id|sick |根据id获取病人信息|
|Post	|/sick/create	|sick	|空|	创建病人信息|
|Get	|/sick/sickdrug	|sick_id	|list[sickdrug]	|获取病人药物推荐、禁忌列表|
|Get	|/sick/sickdrugcount	|sick_id| [{type:'t', count_type:1},...]	|获取病人药物推荐、禁忌药物总数|
|Post	|/answer/speak	|session(可缺省)， sick_id,doctor_id,name,title, content，pics|redirect|提问、回答|