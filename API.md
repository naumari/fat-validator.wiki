* `validate` 校验单个规则
  
  * 参数：`validate(key: string) => Promise<warn: string>`
  * 使用方法
  ```js
  this.$validator.validate('name').then((res) => {
    console.log('name', res)
  })
  ```
  * 使用场景，校验单个规则并返回结果，校验成功为 `''`，失败则为对应的 warn

* `reset` 重置单个规则
 
  * 参数：`reset(key: string)`
  * 使用方法
  ```js
  this.$validator.reset('name')
  ```

* `validateAll` 校验当前全部规则
 
  * 参数及结果：`() =>  Promise<res: Boolean>`
  * 使用方法：
  ```js
  this.$validator.validateAll().then(res => {
  // res 为 Boolean，成功为 true，失败为 false
  });
  ```

* `resetAll` 重置所有检验结果
  
  * 使用方法
  ```js
  this.$validator.resetAll()
  ```