# 前置

Volley [前置設定參考](http://www.androidhive.info/2014/05/android-working-with-volley-library-1/)

Shared Preferences [前置設定參考](http://www.androidhive.info/2012/08/android-session-management-using-shared-preferences/)

# Login

我們的要求：

1.  POST
2.  要傳登入資訊 (格式：JSON)
3.  Headers 有格式要求 (JSON)
4.  要接收回傳值並儲存 (access-token、client、uid)
	1.  儲存我用 Shared Preferences

作法：

1.  StringRequest
用 StringRequest [因為 JSONRequest 好像不能傳 POST Parameters](http://stackoverflow.com/a/31613565)

		// Tag used to cancel the request
		String tag_string_req = "string_req";
		
		StringRequest sr = new StringRequest(第一部分, 第二部分, 第三部分, 第四部分){
			第五部分
		}
		AppController.getInstance().addToRequestQueue(sr, tag_string_req);

	1.  第一部分：Method

			 Request.Method.POST

	2.  第二部分：url
	3.  第三部分：成功 Listener

			new Response.Listener<String>() {
				@Override
				public void onResponse(String response) {
			 		// 頁面跳轉之類的
				}
			}

	4.  第四部分：失敗 Listener

			new Response.ErrorListener() {
				@Override
				public void onErrorResponse(VolleyError error) {
					// 錯誤 Log
				}
			}

	5.  第五部分：傳值、自訂 Headers、接收回傳的 Headers 都寫這，中間不用有逗號。
		1.  傳值要去複寫 getParams()

				@Override
				protected Map<String, String> getParams() {
					Map<String, String> params = new HashMap<>();
						params.put("key", "value");
						return params;
				}

		2.  自訂 Headers 要複寫 getHeaders()
		不過我的 Header 自訂 Content-Type 就會出錯，其他像是 access-token 都沒有問題，但只要拿掉 Content-Type 又可以動了。

				// Login 我就沒寫這段
				@Override
				public Map<String, String> getHeaders() {
					Map<String, String> params = new HashMap<>();
						params.put("Content-Type", "application/json");
						return params;
				}

		3.  接收回傳的 Headers 我沒有直接寫在 onResponse()，因為我拿不到 headers，也許是我當時寫錯，但我後來改用 parseNetworkResponse() 收回來的 Response 再去拿他的 headers 就可以了。
			1.  接收回來的值，我把它存在 Shared Preferences 裡面，之後用於修改會員資料、密碼、登出用。

					@Override
					protected Response<String> parseNetworkResponse(NetworkResponse response) {
						String jsonString;
						String access_token;
						String client;
						String uid;
						try {
							jsonString = new String(response.data, HttpHeaderParser.parseCharset(response.headers));
							access_token = response.headers.get("access-token");
							client = response.headers.get("client");
							uid = response.headers.get("uid");
					 
							// 存進 Shared Preferences
							session.createLoginSession(uid, access_token, client);
					
						} catch (UnsupportedEncodingException e) {
							jsonString = new String(response.data);
						}
						return Response.success(jsonString, HttpHeaderParser.parseCacheHeaders(response));
					}