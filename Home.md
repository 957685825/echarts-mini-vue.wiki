# test

## 安装依赖
```
npm install echarts --S
npm install less less-loader --S
npm install echarts-mini-vue
```
## 使用 配合echarts使用
import * as echarts from 'echarts'; 注意: 要先引入echarts
```
Vue.prototype.$echarts = echarts;
```
import sysTestDome from 'echarts-mini-vue'
```
Vue.use(sysTestDome);


### 场景发布到npm
npm账号：sunyuese
密码：love201314+
邮箱：957685825@qq.com
```
npm run lib
```
npm login
```
npm publish
```


