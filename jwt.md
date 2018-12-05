## 1. 初始化项目
`composer create-project --prefer-dist laravel/lumen lumen-jwt`

## 2. 用composer安装 jwt 拓展包
`composer require tymon/jwt-auth:"^1.0@dev"`

![](https://github.com/a505265375/lumen-jwt/blob/master/1.png?raw=true)

## 3. 在AppServiceProvider 中注册 LumenServiceProvider

`$this->app->register(\Tymon\JWTAuth\Providers\LumenServiceProvider::class);`

![](https://github.com/a505265375/lumen-jwt/blob/master/2.png?raw=true)

## 4. 把下面的代码替换vendor/laravel/lumen-framework/config/auth.php中的内容 (实质上是指明哪些模型要用JWT)

`<?php`

`return [`

    `/*`
    `|--------------------------------------------------------------------------`
    `| Authentication Defaults`
    `|--------------------------------------------------------------------------`
    `|`
    `| This option controls the default authentication "guard" and password`
    `| reset options for your application. You may change these defaults`
    `| as required, but they're a perfect start for most applications.`
    `|`
    `*/`

    `'defaults' => [`
        `'guard' => env('AUTH_GUARD', 'api'),`
    `],`

    `/*`
    `|--------------------------------------------------------------------------`
    `| Authentication Guards`
    `|--------------------------------------------------------------------------`
    `|`
    `| Next, you may define every authentication guard for your application.`
    `| Of course, a great default configuration has been defined for you`
    `| here which uses session storage and the Eloquent user provider.`
    `|`
    `| All authentication drivers have a user provider. This defines how the`
    `| users are actually retrieved out of your database or other storage`
    `| mechanisms used by this application to persist your user's data.`
    `|`
    `| Supported: "session", "token"`
    `|`
    `*/`

    `'guards' => [`
        `'api' => [`
            `'driver' => 'jwt',`
            `'provider' => 'users'`
        `],`
    `],`

    `/*`
    `|--------------------------------------------------------------------------`
    `| User Providers`
    `|--------------------------------------------------------------------------`
    `|`
    `| All authentication drivers have a user provider. This defines how the`
    `| users are actually retrieved out of your database or other storage`
    `| mechanisms used by this application to persist your user's data.`
    `|`
    `| If you have multiple user tables or models you may configure multiple`
    `| sources which represent each model / table. These sources may then`
    `| be assigned to any extra authentication guards you have defined.`
    `|`
    `| Supported: "database", "eloquent"`
    `|`
    `*/`

    `'providers' => [`
        `'users' => [`
            `'driver' => 'eloquent',`
            `'model'  => \App\User::class,`
        `],`
    `],`

    `/*`
    `|--------------------------------------------------------------------------`
    `| Resetting Passwords`
    `|--------------------------------------------------------------------------`
    `|`
    `| Here you may set the options for resetting passwords including the view`
    `| that is your password reset e-mail. You may also set the name of the`
    `| table that maintains all of the reset tokens for your application.`
    `|`
    `| You may specify multiple password reset configurations if you have more`
    `| than one user table or model in the application and you want to have`
    `| separate password reset settings based on the specific user types.`
    `|`
    `| The expire time is the number of minutes that the reset token should be`
    `| considered valid. This security feature keeps tokens short-lived so`
    `| they have less time to be guessed. You may change this as needed.`
    `|`
    `*/`

    `'passwords' => [`
        `//`
    `],`

`];`

## 5. bootstrap/app.php 里以下内同的注释去掉，同时添加auth中间件：


` $app->withFacades();`

 `$app->withEloquent();`

增加如下中间件
` $app->routeMiddleware([`
     `'auth' => App\Http\Middleware\Authenticate::class,`
 `]);`
![](https://github.com/a505265375/lumen-jwt/blob/master/3.png?raw=true)

## 6. 添加一个JWT的key在.env文件 
`php artisan jwt:secret`

以上就配置好了，然后创建模型、控制器、路由来测试


***

基本用法, jwt 会 encode 对应模型的 id，生成token，客户端拿到 token，放在 Authorization header 中
Authorization: Bearer token
验证的逻辑就是 decode token 拿到id，然后找到对应的用户。当然了，你可能需要 encode 额外的字段，那么可以使用 CustomClaims。
``