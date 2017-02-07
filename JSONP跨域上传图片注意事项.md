jsonp+Ajax实现文件上传（服务端设置跨域访问）

前台：

      function submitFile(data, callback) {
           $.ajax({
                   url: "//money." + ule + "/lendvps/yzs/uploadImg.do",
                   type: "post",
                   xhrFields: {                        //需要获取cookie中的参数时需加此凭证，否则无法获取cookie
                         withCredentials: true
                   },
                  dataType: "json",
                  data: data,                         //传递数据是FormData数据格式
                  crossDomain: true,
                  contentType: false, //必须
                  processData: false,
                  //jsonp: "jsoncallback",
                 success: function (res) {
                       callback && callback(res);
                 }
           });
     }

服务端：

       jsonp需在服务端设置：

       //jsonp上传图片，返回response需配置头字段
       String origin =request.getHeader("Origin");     //访问源

       //设置接受凭证，可以获取cookie，不设置，可以获取cookie，但response返回存在问题
       response.setHeader("Access-Control-Allow-Credentials","true");  

       response.addHeader("Access-Control-Allow-Origin", StringUtils.isBlank(origin)? "*" : origin);  //跨域访问，响应请求源
       String requestHeaders = request.getHeader("Access-Control-Request-Headers"); 
       response.setHeader("Access-Control-Allow-Headers", StringUtils.isBlank(requestHeaders) ? "*" : requestHeaders); 
       response.setHeader("Access-Control-Allow-Methods", "POST, OPTIONS");  //允许请求方法post请求
       response.setContentType("application/json;charset=utf-8"); //请求数据格式json