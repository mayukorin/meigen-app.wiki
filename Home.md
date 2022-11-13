# 起動方法
1. 
```
sudo service postgresql start
```

2.
```
rails s
```

# railway に マイグレーション等反映する方法

1. マイグレーション反映
```
railway run rake db:migrate
```
2. seed 反映
```
railway run rake db:seed
```