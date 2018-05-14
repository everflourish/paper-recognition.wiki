### 查询识别的IP文件夹：
停止当前考试的识别结果
<br><br>

|标题|内容|
|------   | ------   |
|接口地址|http://ip:8000/web/query_ip|
|提交方式|POST|

### 传入参数（application/x-www-form-urlencoded）
|字段|是否必填|类型|描述|
|--------   | -----   |-----   |-----   |
|examination_id|是|String|考试ID|
|ip|是|String|文件夹地址|

### 返回参数
|字段|类型|描述|
|--------   | -----   |-----   |
|resultCode|String|判断接口状态返回值<br>000000I：接口调用成功<br>000001E：参数错误<br>000002E：文件夹不存在<br>999999E：系统异常|
|msg|String|描述|
|以下参数在resultCode=000000I时返回|
|result_list|数组|IP文件夹列表|
