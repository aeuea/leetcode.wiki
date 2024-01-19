// axios配置
// interceptors.request：在请求之前对数据做操作
interceptors.request.use((config) => {
  config = {
    url: '',
    transformRequest: [function(data, header) {

    }], // 允许向服务器发送请求前发送数据，只用于post、put\patch请求。场景：数据加密
    transformResponse: [function(data) {

    }], // 再将response传给then或catch的处理逻辑
  }
}, function (err) {
  // 对请求错误做出处理
});
interceptors.response.use((response) => {
  // 返回的状态为2XX开头的都会走此处逻辑
}, function(err) {
  // 非2XX正确的影响均走此处
})