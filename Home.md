欢迎来到霸王餐项目 （welcome to project GoodMeal）\\
店长API：\\
1 CreateShop 创建店面(名称，简介)\\
2 CreateMeal 创建菜品(菜名，简介，价格，图片)\\
3 DeleteMeal 删除菜品(菜品ID)\\
4 QueryReport 查询报表(开始时期，截止时期)\\
\\
客人API\\
1 OrderMeal 点菜(桌号，菜品id) ＊广播给店长和厨师\\
2 QueryLog 查询点菜记录(桌号)\\
\\
厨师API\\
1 MealReady 菜好了(菜品ID) ＊广播给店长和服务员\\
\\
服务员API\\
无，只接收广播\\