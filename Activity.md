#### 2018-03-04 12:21:24
1. 把Tabs的RootPage1 改为 LoggedinPage & 更换了About的icon和name为Music & 每个Page的Title都添加了Logo
2. 在tabs.ts文件中添加了：
```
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
3. Ionic Build & Update GitHub & Deploy to Heroku