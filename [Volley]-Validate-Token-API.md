# 前置

Volley [前置設定參考](http://www.androidhive.info/2014/05/android-working-with-volley-library-1/)

Shared Preferences [前置設定參考](http://www.androidhive.info/2012/08/android-session-management-using-shared-preferences/)

要登入(Shared Preferences 已經存有如 access-token 等等 API 要求傳入的資訊)

# Validate Token

我們的要求：

1.  GET
2.  要傳登入資訊 (格式：JSON)
3.  要傳入 Headers (access-token 等等) 且有格式要求 (JSON)
4.  要接收回傳值並顯示

作法：

1.  JsonObjectRequest
用 JsonObjectRequest 因為他回傳 JSONObject 我可以直接拿到 Headers 

		// Tag used to cancel the request
		String tag_string_req = "string_req";
		
		JsonObjectRequest jor = new StringRequest(第一部分, 第二部分, 第三部分){
			第四部分
		}
		AppController.getInstance().addToRequestQueue(jor, tag_string_req);

	1.  第一部分：url
	2.  第二部分：成功 Listener

			new Response.Listener<JSONObject>() {
				@Override
				public void onResponse(JSONObject response) {
			 		// 顯示回傳的資訊
				}
			}

	3.  第三部分：失敗 Listener

			new Response.ErrorListener() {
				@Override
				public void onErrorResponse(VolleyError error) {
					// 錯誤 Log
				}
			}

	4.  第四部分：自訂 Headers、接收回傳的 Headers 寫這。
		1.  自訂 Headers 要複寫 getHeaders()
		不過我的 Header 自訂 Content-Type 就會出錯，其他像是 access-token 都沒有問題，只要拿掉 Content-Type 又可以動了。

				@Override
				public Map<String, String> getHeaders() {
					Map<String, String> params = new HashMap<>();
						params.put("Content-Type", "application/json"); // 這句我沒寫
						params.put("access-token", "access-token");
						return params;
				}