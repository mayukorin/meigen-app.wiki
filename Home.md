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

# Cloud Function アクセス

https://console.cloud.google.com/functions/details/us-central1/meigen-recomment?env=gen1&project=eighth-ridge-348103