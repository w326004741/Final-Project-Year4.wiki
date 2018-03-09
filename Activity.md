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