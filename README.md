# 新生学生减写
个个个个渭学
SX=['鼠','牛','虎','兔','龙','蛇','马','羊','猴','鸡','狗','猪']
age=int(input("请输入你的年龄:"))
if age<=0 :
    print('年龄必须大于0')
elif age<=12 :
    print('你的生肖是:'+SX[age-1])
else :
    ages=(age-1)%12
    print('你的生肖是'+SX[ages])    
    
