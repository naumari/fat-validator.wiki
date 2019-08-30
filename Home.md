欢迎使用 fat-validator

首先你需要在全局引入 fat-validator 插件，例如

```js
import validator from "./validator";
Vue.use(validator);
```

同时在你所需要的表单页，`mixins` 关联状态

```js
export default {
  mixins: [popupWin, validatorMixin],
  //...
}
```

之后，你需要在 `<template />` 内引入的组件内引入 `v-validate.input.blur="'name'"` 指令来关联组件、触发事件以及校验规则。

```html
<form-item title="姓名" info="姓名不能修改" :warn="validateResult.name">
   <el-input
      v-model="name"
      placeholder="请输入内容"
      v-validate.input="'name'"
      @blur="$validator.validate('name')"
   />
</form-item>
// .input 等后缀代表，触发检验规则的时机，也就是事件
// ="'name'" 代表其校验规则
// validateResult.name 代表检验结果，成功为 ''，失败则显示 warn 字段
// @blur="$validator.validate('name')" 添加blur也触发校验
```

校验规则维护在 `<script />` 中，例如

```js
export default {
  validator() {
    return {
      name: [
        {
          need: () => !!this.name,
          warn: "不能为空"
        },
        {
          need: () =>
            new Promise(resolve => {
              setTimeout(() => {
                resolve(!/_/g.test(this.name));
              }, 1000);
            }),
          warn: "名称不能包含下滑线"
        },
        {
          need: () =>
            new Promise(resolve => {
              setTimeout(() => {
                resolve(/\D/g.test(this.name));
              }, 500);
            }),
          warn: "名称不能包含数字"
        },
        {
          need: () => this.name.length <= 20,
          warn: "不能超过20个字符"
        }
      ],
    };
  },
}
```

其中，need function 必须为箭头函数，方便你将 `this` 指向当前组件，方便访问数据，其 `return` 的值会被转化为 true \ false，用于表示当前校验规则的成功或失败。