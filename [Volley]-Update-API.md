# 前置

Volley [前置設定參考](http://www.androidhive.info/2014/05/android-working-with-volley-library-1/)

Shared Preferences [前置設定參考](http://www.androidhive.info/2012/08/android-session-management-using-shared-preferences/)

要登入(Shared Preferences 已經存有如 access-token 等等 API 要求傳入的資訊)

# Update

我們的要求：

1.  PUT
2.  要傳修改的資訊 (格式：JSON)
3.  要傳入 Headers (access-token 等等) 且有格式要求 (JSON)

作法：

1.  StringRequest
用 StringRequest [因為 JSONRequest 好像不能傳 Parameters](http://stackoverflow.com/a/31613565)

		// Tag used to cancel the request
		String tag_string_req = "string_req";
		
		StringRequest sr = new StringRequest(第一部分, 第二部分, 第三部分, 第四部分){
			第五部分
		}
		AppController.getInstance().addToRequestQueue(sr, tag_string_req);

	1.  第一部分：Method

			 Request.Method.PUT

	2.  第二部分：url
	3.  第三部分：成功 Listener

			new Response.Listener<String>() {
				@Override
				public void onResponse(String response) {
			 		// 顯示更新成功然後頁面跳轉之類的
				}
			}

	4.  第四部分：失敗 Listener

			new Response.ErrorListener() {
				@Override
				public void onErrorResponse(VolleyError error) {
					// 錯誤 Log
				}
			}

	5.  第五部分：傳值、自訂 Headers 都寫這，中間不用有逗號。
		1.  傳值要去複寫 getParams()

				@Override
				protected Map<String, String> getParams() {
					Map<String, String> params = new HashMap<>();
						params.put("姓氏", "王");
						params.put("名字", "小明");
						return params;
				}

		2.  自訂 Headers 要複寫 getHeaders()
		不過我的 Header 自訂 Content-Type 就會出錯，其他像是 access-token 都沒有問題，只要拿掉 Content-Type 又可以動了。

				@Override
				public Map<String, String> getHeaders() {
					Map<String, String> params = new HashMap<>();
						params.put("Content-Type", "application/json"); // 這句我沒寫
						params.put("access-token", "access-token");
						return params;
				}
