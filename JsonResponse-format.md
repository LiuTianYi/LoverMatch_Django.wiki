##JsonResponse格式
####**signup**方法  

{'code':0}----注册成功

{'code':-1}----用户名即邮箱已被注册过

{'code':-2}----昵称已被注册过

####**login**方法  

{'code':0}----登录成功

{'code':-1}----用户没有注册

{'code':-2}----没有用post方法请求

{'code':-3}----已注册，但是没有验证邮箱

####**logout**方法  

{'code':0}----登出成功

{'code':-1}----登出异常

####**writeoff**方法  

{'code':0}----注销成功

{'code':-1}----注销失败


####**showinfo**方法

{'code':0, 'data':{个人数据}, 'features':{特征数据}, 'percentage':{比例数据}}----显示个人信息成功，

{'code':-1}----session过期或未找到session

####**match**方法  

{'code':0, 'lovermatch':[({'name':xxx, 'age':22}, 0.95), ], 'lovermatched':[({'name':xxx, 'age':22}, 0.95), ]}----匹配成功，返回的JSON中含有两个长度为n的列表，元素按匹配度大小排序

{code:-1}----当前用户不存在（数据库无记录或session失效）或当前用户不唯一

####**upload_photo**方法  

{'code':0}----上传成功

{'code':-1}----文件上传了，但是更新photoAddress失败

{'code':-2}----没有选择文件

{'code':-3}----没有用POST方法

####**detect_photo**方法  

{'code':0}----此照片是人脸

{'code':-1}----此照片不是人脸，让用户重新上传


####**update_self**方法  

{'code':0}----更新成功

{'code':-1}----用户没有登录

{'code':-2}----用户想要更新的昵称已经被使用

{'code':-3}----更新失败

{'code':-4}----前端给的数据格式有问题
