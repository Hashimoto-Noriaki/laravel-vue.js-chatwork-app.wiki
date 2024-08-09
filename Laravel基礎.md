### ルーティング

```web.php
Route::post('signup','Auth\RegisterController@register')->name('signup.post');
 ```
```->name() はルーティングを命名して、ルーティングを呼び出しやすくする。```

#　RegistersUsers の中身

https://github.com/laravel/framework/blob/6.x/src/Illuminate/Foundation/Auth/RegistersUsers.php

### 名前空間
- ```namespace```  このクラス全体の名前空間

- ```use``` 他のクラスを外部から呼び出すときに使う

***namespace や use という記述が「名前空間」***
「どのクラスを呼び出して使うのか？」を示す。


https://qiita.com/Hashimoto-Noriaki/items/c1b983b42d647b2cdb76#%E5%90%8D%E5%89%8D%E7%A9%BA%E9%96%93namespace

