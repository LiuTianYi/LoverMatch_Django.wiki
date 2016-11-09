###个人信息数据格式  
db.restaurants.insert(  
   {  
      "userName" : "lee@163.com",//邮箱  
      "password" : "lee",//密码  
      "name" : lee , //昵称  
      "photoAddresss" : "/home/lovermatch/lee.jpg" ,//照片存储地址  
      "age" : 24 ,//年龄  
      "gender" : "male" ,//性别  
      "height" : 176 ,//身高  
      "weight" : 69 ,//体重  
      "hometownId" : [02, 13, 45] ,//省、市、县的id  
      "universityId" : 01 ,//大学的对应id  
      "major1" : 12 ,//一级学科 
      "major2" : 12 ,//二级学科
      "major3" : 12 ,//专业
      "gradeId" : 2 ,//年级id  
      "constellationId" : 06 ,//星座id  
      "hobbiesId" : [01,03,05,08] ,//爱好id列表  
      "virified" : false ,//是否被确认过  
      "loverMatch" : null ,//匹配信息列表，默认为空  
      "loverMatched" : null ,//被匹配信息列表，默认为空  
      "features" : {//想找的理想对象特征  
         "age" : [18, 24] ,//年龄在18~24岁  
         "gender" : "female" ,//性别为女  
         "height" : [160, 170] ,//身高在160~170之间  
         "weight" : [50, 60] ,//体重在50~60kg之间  
         "hometownId" : [\[01,03,12],[01,04,10],[01,02,03]\] ,//家乡地址id列表  
         "universityId" : [01,03,04] ,//大学id列表  
         "schoolId" : [01,02,12] ,//专业id列表  
         "constellationId" : [12,13] ,//星座id列表  
         "hobbiesId" : [12,13,15] //爱好id列表  
      },  
      "percentage" : {//理想对象的各部分要求所占比例，和为1  
         "age" : 0.1,//年龄所占比例为0.1，以下类推  
         "gender" : 0.2,  
         "height" : 0.1,  
         "weight" : 0.1,  
         "hometownId" : 0.3,  
         "universityId" : 0.2,  
         "schoolId" : 0,  
         "constellationId" : 0,  
         "hobbiesId" : 0  
      }  
)  