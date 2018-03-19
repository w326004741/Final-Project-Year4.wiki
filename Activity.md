## 2018-03-04 12:21:24
1. 把Tabs的RootPage1 改为 LoggedinPage & 更换了About的icon和name为Music & 每个Page的Title都添加了Logo
2. 在tabs.ts文件中添加了：
```ts
import { AngularFireAuth } from 'angularfire2/auth';
·····
·····
·····
tab1Root = LoggedinPage;
·····
·····
constructor(private fire: AngularFireAuth) {
    this.email = fire.auth.currentUser.email;
  }
```
3. Ionic Build & Update GitHub & Deploy to Heroku ✅

## 2018-03-08 10:35:52
1. About Page成为播放器主页面。   
2. 在about.html 设计主要播放按钮 播放 - 上一首 - 下一首   
```html
<ion-item>
        <button ion-button class="circle" color="danger" small>
            <ion-icon name='skip-backward'></ion-icon>
          </button>

        <button ion-button  class="circle" color="danger" icon-only  small>
            <ion-icon name='play' style="zoom:1.0;"></ion-icon>
            <!-- style="zoom:1.0;" and small: setting icon size -->
          </button>

          <button ion-button  class="circle" color="danger">
              <ion-icon name='skip-forward'></ion-icon>
            </button>
    </ion-item>
```
3. 在about.scss 设计button class="circle"    
```css
#music{
    // setting button to circle/round
    .circle{
        position: relative;
        //display:block;
        height: 35px;
         width: 35px;
        border-radius: 50%;
        //border: 1px solid red;
        //align-items: center;
    }
}
```

4. Ionic Build & Update GitHub & Deploy to Heroku ✅

## 2018-03-09 17:42:51
1. update resetpwd.html but no have function about resetpassword().

## 2018-03-14 20:28:59 
- how to re-install ios platform in ionic - https://dearsw.github.io/2016/11/11/ionic-%E5%BC%80%E5%8F%91/
```
1. ionic platform remove ios／android (先删掉原来的ios platform config文件)
2. ionic platform add ios／android (再重新添加)
```
- cordova run --list --emulator (查看模拟器机型)
- ionic cordova emulate ios --target="iPhone-6s" (改变模拟器机型)

## 2018-03-19
### How to hide/ remove the ion-tabs in ionic 3
- https://stackoverflow.com/questions/48536354/how-to-hide-remove-the-ion-tabs-in-ionic-3
- http://www.ionic.wang/article-index-id-89.html
```ts
import { App } from 'ionic-angular';           //1.引入App类
 
   constructor(private app:App) {}                 //2.声明初始化app对象
 
   this.app.getRootNav().push(nextPage);       //3.调用this.app.getRootNav() 从根页面跳转就可以了
   or 
   this.app.getRootNav().setRoot(Login);

```