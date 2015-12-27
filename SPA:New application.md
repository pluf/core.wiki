تمام نرم افزارهایی که در گروه پلاف توسعه پیدا میکند در مخزن زیر قرار دارند:

* [Pluf SPA On GitLab](https://gitlab.com/groups/pluf-spa)

در صورتی که تمایل دارید کارهای خود را با نام گروه تووسعه دهید، درخواست خود را برای گروه ارسال کنید.

پیش از توسعه یک نرم افزار جدید باید یک سرویس محلی راه اندازی کنید تا بتوانید یک نرم افزار جدید توسعه دهید. راهنمای مربوط به این کار در مسیر زیر ایجاد شده است:

* [[SPA:Loacl server with nginx]]

# مرور کلی

ایجاد یک نرم افزار شامل موارد زیر میشود:

- ایجاد ساختار نرم افزار
- ایجاد توصیف نرم افزار
- پیاده سازی نرم افزار
- تست و رفع خطا


در این مستند هر یک از این موارد را به صورت جداگانه تشریج میکنیم.


# ساختار نرم افزار

نرم افزار یک ساختار کاملا ساده دارد که بر اساس پوشهها ایجاد میشود.

اینجا فرض میکنیم که شما یکی از اعضای تیم هستید و میخواهید یک نرم افزار جدید توسعه دهید. برای این کار ابتدا به صفحه گروه روی GitLab بروید و یک پروژه جدید ایجاد کنید.

نام پروژه باید بدون فاصله و همگی به حروف کوچک انگلیسی باشد. این نام به عنوان شناسه یکتا برنامه شما در نظر گرفته میشود.

برای نمونه فرض کنید که یک نرم افزار با نام example مدل نظر باشد. برای این کار یک پروژه به همین ایجاد کنید.

پروژه ایجاد شده را در مسیر اصلی سرور محلی خودر کلون کنید:

    ~/git/pluf-spa> git clone https://gitlab.com/pluf-spa/example.git
    Cloning into 'example'...
    warning: You appear to have cloned an empty repository.
    Checking connectivity... done.

با این کار یک پوشه به نام example در مسیر رشه پروژه ایجاد خواهد شد. 

در صورتی که تمایلی به ایجاد پروژه در گروه ندارید، تنها کافی است که در این مسیر یک پوشه جدید به نام نرم افزار خود ایجاد کنید.

حال در پوشه مورد نظر یک پرونده به نام index.html ایجاد کنید و متن زیر را در آن رونوشت کنید:

    <!DOCTYPE html>
    <html>
    <body>
    <h1>My First Heading</h1>
    <p>My first paragraph.</p>
    </body>
    </html>

حال آدرس زیر را در صفحه کاوشگر خود باز کنید:

    http://localhost:1212/example

صفحهای که ایجاد کرده اید نمایش داده خواهد شد.

![Example page](img/spa-example-app.png)


# توصیف نرم افزار

پیش از این یک نرم افزار در سرور واقع نصب و راه اندازی شود، توصیف آن بررسی و اعتبار سنجی خواهد شد. این توصیف شامل خصوصیتهای نرم افزار، منابع و سرویسهایی مورد نیاز آن است.

مستند ایجاد و  مدیریت توصیف کی نرم افزار در پیوندهای زیر آورده شده است:

* [[SPA:SPA Description]]

توصییف در یک پرونده به نام spa.json ایجاد میشود. این توصیف برای این برنامه ما به صورت زیر خواهد بود:

    {
        "name": "example",
        "version": "0.1.0",
        "description": "Example SPA",
        "license": "MIT",
        "homepage": "http://dpq.co.ir",
        "authors": [
            "mostafa barmshory <mostafa.barmshory@dpq.co.ir>"
        ],
        "keywords": [
            "Client",
            "Web",
            "Example"
        ],
        "view" : "/index.html",
        "appcache" : "no",
        "src" : [ ],
        "resource" : [
                "index.html"
        ],
        "logo" : { },
        "link" : [],
        "meta" : [],
        "dependencies": {}
    }

# پیاده سازی

کاری که میخواهیم در اینجا انجام دهید، نمایش اطلاعات کاربر جاری در یک صفحه است.

## وابستگیها و کتابخانهها

تمام کتابخانهها به صورت خودکار در سرور به برنامهها اضافه میشود. این کار برای ایجاد امنیت و کاهش حجم ارسال دادهها است.

فعلا سیستم ساخت خودکاری برای این کار وجود ندارد. برای همین باید کتابخانههای زیر را دانلود کنید و توی پوشه lib بریزیر:

- [angularjs](https://code.angularjs.org)
- [angular-pluf](https://github.com/phoenix-scholars/angular-pluf)

یک راه ساده برای این کار، استفاده از bower است. دستور زیر این کار را به صورت خودکار انجام میدهد:

    bower install angular
    bower install angular-pluf

نکته: تمام کتابخانهها را در مسیر lib قرار بدید و مراقب باشید که این پوشه به عنوان منابع پروژه به git اضافه نشود.

سرور این کار را به صورت خودکار انجام میدهد برای همین این وابستگیها را در تصوصیف برنامه قرار دهید:


        "dependencies": {
            "angular":"~1.4.0",
            "angular-pluf":"~0.1.0"
        }
        
حالا توی پرونده index.html دو خط زیر رو اضافه کنید:

    <script type="text/javascript" src="lib/angular/angular.min.js"></script>
    <script type="text/javascript" src="lib/angular-pluf/src/pluf.js"></script>

### پیاده سازی

حالا یک پرونده به نام module.js ایجاد کنید و کد زیر رو توش بنویسید:

    'use strict';

    var app = angular.module('app', ['pluf'])
    //
    .controller('MainController', function($scope, $usr) {
    
        $usr.session().then(function(user){
            $scope.user = user;
        });
    });

صفحه اصلی رو به صورت زیر تغییر بدید:

    <!DOCTYPE html>
    <html>
    <body ng-app="app" ng-controller="MainController">
        <h1>My First Heading</h1>
        <p>My first paragraph.</p>

        <ul>
            <li>{{user.login}}</li>
            <li>{{user.first_name}}</li>
            <li>{{user.email}}</li>
        </ul>

        <script type="text/javascript" src="lib/angular/angular.min.js"></script>
        <script type="text/javascript" src="lib/angular-pluf/src/pluf.js"></script>

        <script type="text/javascript" src="module.js"></script>
    </body>
    </html>
    
در نهایت توصیف نرم افزار را هم به صورت زیر تغییر بدید:

    {
    "name": "example",
    "version": "0.1.0",
    "description": "Example SPA",
    "license": "MIT",
    "homepage": "http://dpq.co.ir",
    "authors": [
        "mostafa barmshory <mostafa.barmshory@dpq.co.ir>"
    ],
    "keywords": [
        "Client",
        "Web",
        "Example"
    ],
    "view" : "/index.html",
    "appcache" : "no",
    "src" : [ 
        "module.js"
    ],
    "resource" : [
            "index.html"
    ],
    "logo" : { },
    "link" : [],
    "meta" : [],
    "dependencies": {
        "angular": "~1.4.0",
        "angular-pluf":"~0.1.0"
    }
    }

با این کار نرم افزار ایجاد شده و شما میتوانید اطلاعات کاربر جاری را روی صفحه نمایش دهید.


# تست و رفع خطا

این کار با استفاده از chromium انجام خواهیم داد. کلید میان برو Ctrl+Shift+C را فشار دهید تا صفحه رفع خطا به صورت زیر باز شود:

![Debug view](img/spa-example-debug.png)

