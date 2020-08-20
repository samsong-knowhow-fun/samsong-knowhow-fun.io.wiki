# 内部接口
### 请求方式
	url：http://ip:port/gapi_platform/api/gateway_internal.do
	方式：POST
	参数格式：json
	
### 参数说明
<table>
	<tr>
    	<th width=10%, bgcolor=#aaaaaa >参数名</th>
    	<th width=15%, bgcolor=#aaaaaa>字段名</th>
    	<th width="20%", bgcolor=#aaaaaaa>类型(最大长度)</th>
    	<th width="15%", bgcolor=#aaaaaaa>是否必须</th>
    	<th width="30%", bgcolor=#aaaaaaa>备注</th>
    	<th width="20%", bgcolor=#aaaaaaa>示例</th>
	</tr>
	<tr>
    	<td align="center" bgcolor=#eeeeee> 用户ID </td>
    	<td align="center" bgcolor=#eeeeee> user_id </td>
    	<td align="center" bgcolor=#eeeeee> string(32) </td>
    	<td align="center" bgcolor=#eeeeee> 必须 </td>
    	<td align="center" bgcolor=#eeeeee> 原平台用户ID </td>
    	<td align="center" bgcolor=#eeeeee> </td>
	</tr>
	<tr>
    	<td align="center" bgcolor=#aaaaaa> 渠道ID </td>
    	<td align="center" bgcolor=#aaaaaa> app_id  </td>
    	<td align="center" bgcolor=#aaaaaa> string(256) </td>
    	<td align="center" bgcolor=#aaaaaa> 必须 </td>
    	<td align="center" bgcolor=#aaaaaa> 渠道ID </td>
    	<td align="center" bgcolor=#aaaaaa> </td>
	</tr>
	<tr>
    	<td align="center" bgcolor=#eeeeee> 游戏平台码</td>
    	<td align="center" bgcolor=#eeeeee> game_platform_code  </td>
    	<td align="center" bgcolor=#eeeeee> string(32) </td>
    	<td align="center" bgcolor=#eeeeee> 必须 </td>
    	<td align="left" bgcolor=#eeeeee> 
    			BZ_GAME_KY  
    			<br>
    			BZ_GAME_MG  
    			<br>
    			BZ_GAME_AG
    			<br>  
    			BZ_GAME_PT
    			<br>  
    			BZ_GAME_VR 
    	</td>
    	<td align="center" bgcolor=#eeeeee> </td>
	</tr>
	<tr>
    	<td align="center" bgcolor=#aaaaaa> 金额 </td>
    	<td align="center" bgcolor=#aaaaaa> amount  </td>
    	<td align="center" bgcolor=#aaaaaa> string(256) </td>
    	<td align="center" bgcolor=#aaaaaa> 不是 </td>
    	<td align="center" bgcolor=#aaaaaa> 上下分金额 </td>
    	<td align="center" bgcolor=#aaaaaa>  </td>
	</tr>
	<tr>
    	<td align="center" bgcolor=#eeeeee> 访问IP</td>
    	<td align="center" bgcolor=#eeeeee> user_ip  </td>
    	<td align="center" bgcolor=#eeeeee> string(32) </td>
    	<td align="center" bgcolor=#eeeeee> 必须 </td>
    	<td align="center" bgcolor=#eeeeee> 本机IP</td>
    	<td align="center" bgcolor=#eeeeee> </td>
	</tr>
	<tr>
    	<td align="center" bgcolor=#aaaaaa> 订单编号 </td>
    	<td align="center" bgcolor=#aaaaaa> order_no  </td>
    	<td align="center" bgcolor=#aaaaaa> string(256) </td>
    	<td align="center" bgcolor=#aaaaaa> 不是 </td>
    	<td align="center" bgcolor=#aaaaaa> 唯一编号 </td>
    	<td align="center" bgcolor=#aaaaaa>  </td>
	</tr>
	<tr>
    	<td align="center" bgcolor=#eeeeee> 操作方法</td>
    	<td align="center" bgcolor=#eeeeee> method  </td>
    	<td align="center" bgcolor=#eeeeee> string(32) </td>
    	<td align="center" bgcolor=#eeeeee> 必须 </td>
    	<td align="left" bgcolor=#eeeeee> 
    		bz.trade.transfer.credit(上分)
    		bz.trade.take.now(下分)
    		bz.user.account.freeze(冻结用户)
    		bz.user.offline(强制用户下线) 
    		bz.trade.get.balance(获取余额)
    	</td>
    	<td align="center" bgcolor=#eeeeee> </td>
	</tr>
	<tr>
    	<td align="center" bgcolor=#aaaaaa> 冻结状态 </td>
    	<td align="center" bgcolor=#aaaaaa> is_freeze  </td>
    	<td align="center" bgcolor=#aaaaaa> string(256) </td>
    	<td align="center" bgcolor=#aaaaaa> 不是 </td>
    	<td align="center" bgcolor=#aaaaaa> true(冻结) | false(解冻) </td>
    	<td align="center" bgcolor=#aaaaaa> true </td>
	</tr>
	<tr>
    	<td align="center" bgcolor=#eeeeee> 下所有分标志</td>
    	<td align="center" bgcolor=#eeeeee> withdraw_all  </td>
    	<td align="center" bgcolor=#eeeeee> number </td>
    	<td align="center" bgcolor=#eeeeee> 不是 </td>
    	<td align="center" bgcolor=#eeeeee> 0 | 1 </td>
    	<td align="center" bgcolor=#eeeeee> 0 </td>
	</tr>
</table>

###返回值说明
<table>
	<tr>
    	<th width=20%, bgcolor=#aaaaaa>格式</th>
		<th width=80%, bgcolor=#aaaaaa>示例</th>
	</tr>
	<tr>
    	<td align="center" bgcolor=#eeeeee> json格式 </td>
		<td align="center" bgcolor=#eeeeee> 
			{
				"code" : 200, 
				"data" : {}
				"msg" : ""
			} 
		</td>
	</tr>
</table>

<table>
	<tr>
		<th width=30%, bgcolor=#aaaaaa>字段名</th>
		<th width=30%, bgcolor=#aaaaaa>值</th>
		<th width=40%, bgcolor=#aaaaaa>示例</th>
    </tr>
    <tr>
    	<td align="center" bgcolor=#eeeeee> code </td>
    	<td align="center" bgcolor=#eeeeee> 200：正常 400：异常，内部错误 </td>
     	<td align="center" bgcolor=#eeeeee> 200  </td>
    </tr>
    <tr>
    	<td align="center" bgcolor=#aaaaaa> data </td>
    	<td align="center" bgcolor=#aaaaaa> 
				空值
		</td>
    	<td align="center" bgcolor=#aaaaaa>
		</td>
    </tr>
    <tr>
    	<td align="center" bgcolor=#eeeeee> msg </td>
    	<td align="center" bgcolor=#eeeeee> 成功/错误原因 </td>
     	<td align="center" bgcolor=#eeeeee>  </td>
    </tr>
</table>

#扩展接口
以上参数以数组的形式提供可实现同时多个post请求

###example:
[
<br>
```josn
{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_KY", "method":"bz.trade.get.balance"},{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_KY", "method":"bz.trade.get.balance"},{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_KY", "method":"bz.trade.get.balance"},{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_MG", "method":"bz.trade.get.balance"},{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_KY", "method":"bz.trade.get.balance"},{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_KY", "method":"bz.trade.get.balance"},{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_AG", "method":"bz.trade.get.balance"}
```
<br>
]

###curl example：
curl -H "Content-Type:application/json" -X POST -d '<br>
{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_KY", "method":"bz.trade.get.balance"},{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_KY", "method":"bz.trade.get.balance"},{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_KY", "method":"bz.trade.get.balance"},{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_MG", "method":"bz.trade.get.balance"},{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_KY", "method":"bz.trade.get.balance"},{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_KY", "method":"bz.trade.get.balance"},{"user\_id":"danke001","app\_id":"198600200737271808","game\_platform\_code":"BZ\_GAME\_AG", "method":"bz.trade.get.balance"}
<br> 
http://ip:port/gapi_platform/api/gateway_internal.do
