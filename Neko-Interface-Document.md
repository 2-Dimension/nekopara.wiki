
## 

## User

### Common Login

[user.example.com/v1/login]()

`Method` POST <br />

Parameters	| Type		| Necessity	| Example	| Desc
---		| ---		| ---		| ---		| ---
user		| String	| true		| a@loli.me	| 用户名
password	| String	| true		| 略		| 密码（RSA加密）
captcha		| String	| false		| ABCD		| 验证码
keep		| Boolean	| false		| 0		| 是否需要保持登录状态

```
{
	"code": 0,
	"crossDomain": ""
}
```
