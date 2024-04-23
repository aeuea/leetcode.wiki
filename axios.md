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

# axios拦截器防重处理
在request、response拦截器中，做防重处理。
// 请求防重
axios.request.use((config) => {
if (config.method === 'post') {
   config.cancelToken = new CancelToken((canceler) => removeHandler(config, canceler));
}
})
// 接口返回防重
axios.response.use((response) => {
  config.method === 'post' ? removeHandler(response.config) : null;
})
let pending = [];
const removeHandler = (config, canceler) => {
  // 如果pending中已有相应的请求接口，则取消掉本次请求
  if (has) {
    if (canceler) {
       canceler();
    }
    pending.splice(url, 1);
  } else {
    if (canceler) {
       pending.push(url)
    }
   }
}