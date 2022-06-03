<html>
<body>
<!--StartFragment--><h1 id="introduction" style="font-size: 25px; margin: 0px 836.5px 21px 0px; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-weight: bold; padding: 0.5em 28px; box-sizing: border-box; display: block; clear: both; border-top: 0px solid rgb(204, 204, 204); border-bottom: 1px solid rgb(204, 204, 204); background-color: rgb(253, 253, 253); color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Introduction</h1><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">All shell commands are CURL. You can read more about CURL<span> </span><a href="https://curl.haxx.se/" style="background-color: transparent; color: rgb(255, 255, 255); text-decoration: none; border-bottom: 1px dashed rgb(204, 204, 204);">here</a>.</p></blockquote><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Forus Platform provides a complete RESTful API for developers which allows full access to all the functionalities on the exchange. Forus Platform also support websocket for real-time updates.</p><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">These endpoints are categorized into public and private. Public endpoints allow you to access public information such as price ticker, orderbook etc while private endpoints require authentication and allow you to get your balance, active orders as well as placing orders.</p><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">We have language bindings in Shell with CURL and you can view code examples in the dark area on the right.</p><h1 id="authentication" style="font-size: 25px; margin: 2em 836.5px 21px 0px; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-weight: bold; padding: 0.5em 28px; box-sizing: border-box; display: block; clear: both; border-top: 1px solid rgb(204, 204, 204); border-bottom: 1px solid rgb(204, 204, 204); background-color: rgb(253, 253, 253); color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Authentication</h1><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">To authorize, use this code:</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight shell tab-shell" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;"><span class="c" style="color: rgb(144, 144, 144);"># With shell, you can just pass the correct header with each request</span>
curl <span class="nt" style="color: rgb(249, 38, 114);">-X</span> POST
  <span class="nt" style="color: rgb(249, 38, 114);">-H</span> <span class="s2" style="color: rgb(230, 219, 116);">"api-key: </span><span class="nv" style="color: rgb(255, 255, 255);">$API_KEY</span><span class="s2" style="color: rgb(230, 219, 116);">"</span>
  <span class="nt" style="color: rgb(249, 38, 114);">-H</span> <span class="s2" style="color: rgb(230, 219, 116);">"api-signature: </span><span class="nv" style="color: rgb(255, 255, 255);">$API_SIGNATURE</span><span class="s2" style="color: rgb(230, 219, 116);">"</span>
  <span class="nt" style="color: rgb(249, 38, 114);">-H</span> <span class="s2" style="color: rgb(230, 219, 116);">"api-expires: </span><span class="nv" style="color: rgb(255, 255, 255);">$API_EXPIRES</span><span class="s2" style="color: rgb(230, 219, 116);">"</span>
  <span class="s2" style="color: rgb(230, 219, 116);">"api_endpoint_here"</span>
</code></pre></div><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Make sure to replace<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">$API_KEY</code>,<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">$API_SIGNATURE</code>, and<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">$API_EXPIRES</code><span> </span>with your own key, signature, and expires values.</p></blockquote><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Forus Platform uses HMAC-SHA256 authentication for private user access to the API. HMAC-SHA256 takes a string and secret key (your<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">api-secret</code>) and outputs an encoded signature (your<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">api-signature</code>). The string being encoded should follow the format<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">${METHOD}${PATH}${api-expires}</code>, where<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">METHOD</code><span> </span>is the HTTP method of the request,<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">PATH</code><span> </span>is the path of the request, and<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">api-expires</code><span> </span>is a unix timestamp indicating when the request expires. If the request includes a body, the JSON body object should be appended to the string being encoded e.g.<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">${METHOD}${PATH}${api-expires}${JSON_BODY}</code>. You can use an online<span> </span><a href="https://www.freeformatter.com/hmac-generator.html" style="background-color: transparent;">HMAC generator</a><span> </span>to generate the signature.</p><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Examples of strings being encoded:</p><ul style="margin-right: 836.5px; padding: 0px 28px 0px 43px; box-sizing: border-box; display: block; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="line-height: 1.6; margin-top: 0px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">GET</code><span> </span>request to<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">https://app.foruspf.com/api/v2/user/balance</code><span> </span>that expires at<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">1575516146</code><ul><li style="line-height: 1.6; margin-top: 0px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">GET/v2/user/balance1575516146</code></li></ul></li><li style="line-height: 1.6; margin-top: 0px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">POST</code><span> </span>request to<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">https://app.foruspf.com/api/v2/order</code><span> </span>that expires at<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">1575516146</code><span> </span>with body<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">{"symbol":"btc-usdt","side":"buy","size":0.001,"type":"market"}</code><ul><li style="line-height: 1.6; margin-top: 0px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">POST/v2/order1583284849{"symbol":"btc-usdt","side":"buy","size":0.001,"type":"market"}</code></li></ul></li></ul><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">You can register for a new Forus Platform<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">api-key</code><span> </span>and<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">api-secret</code><span> </span>in the<span> </span><a href="https://app.foruspf.com/security" style="background-color: transparent;">security section</a><span> </span>of app.foruspf.com.</p><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Forus Platform expects<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">api-key</code>,<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">api-signature</code>, and<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">api-expires</code><span> </span>to be included in all Private API requests to the server in the request header with the following format:</p><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight plaintext" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;">api-key: &lt;API_KEY&gt;
api-signature: &lt;API_SIGNATURE&gt;
api-expires: &lt;API_EXPIRES&gt;
</code></pre></div><aside class="notice" style="display: block; margin-right: 836.5px; padding: 1em 28px; box-sizing: border-box; margin-top: 1.5em; margin-bottom: 1.5em; background: rgb(143, 188, 212); line-height: 1.6; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span> </span>You must replace<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">API_KEY</code>,<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">API_SIGNATURE</code>, and<span> </span><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">API_EXPIRES</code><span> </span>with your own values.</aside><ul style="margin-right: 836.5px; padding: 0px 28px 0px 43px; box-sizing: border-box; display: block; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"></ul><h1 id="public" style="font-size: 25px; margin: 2em 836.5px 21px 0px; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-weight: bold; padding: 0.5em 28px; box-sizing: border-box; display: block; clear: both; border-top: 1px solid rgb(204, 204, 204); border-bottom: 1px solid rgb(204, 204, 204); background-color: rgb(253, 253, 253); color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Public</h1><h2 id="health" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 19px; font-weight: bold; margin-right: 836.5px; padding: 1.2em 28px; box-sizing: border-box; display: block; clear: both; margin-top: -21px; margin-bottom: 0px; border-top: none; background-image: linear-gradient(rgba(255, 255, 255, 0.2), rgba(255, 255, 255, 0)); color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Health</h2><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Request</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight shell tab-shell" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;">curl <span class="nt" style="color: rgb(249, 38, 114);">-X</span> GET <span class="s2" style="color: rgb(230, 219, 116);">"https://app.foruspf.com/api/v2/health"</span>
</code></pre></div><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Response</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight json tab-json" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;"><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"name"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"Forus Platform"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"version"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2.1.0"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"host"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"https://app.foruspf.com/api"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"basePath"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"/v2"</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span><span class="p">}</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span></code></pre></div><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This endpoint retrieves the exchange's basic information and checks its health.</p><h3 id="http-request" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 15px; font-weight: bold; margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; margin-top: 2.5em; margin-bottom: 0.8em; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">HTTP Request</h3><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">GET https://app.foruspf.com/api/v2/health</code></p><h2 id="constants" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 19px; font-weight: bold; margin-right: 836.5px; padding: 1.2em 28px; box-sizing: border-box; display: block; clear: both; margin-top: 4em; margin-bottom: 0px; border-top: 1px solid rgb(204, 204, 204); background-image: linear-gradient(rgba(255, 255, 255, 0.2), rgba(255, 255, 255, 0)); color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Constants</h2><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Request</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight shell tab-shell" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;">curl <span class="nt" style="color: rgb(249, 38, 114);">-X</span> GET <span class="s2" style="color: rgb(230, 219, 116);">"https://app.foruspf.com/api/v2/constants"</span>
</code></pre></div><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Response</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight json tab-json" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;"><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"coins"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"xht"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"id"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">1</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"fullname"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"Forus Platform Token"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"symbol"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"xht"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"active"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"verified"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"allow_deposit"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"allow_withdrawal"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"withdrawal_fee"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">20</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"min"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">1</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"max"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">1000000</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"increment_unit"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">1</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"created_at"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2019-08-09T10:45:43.367Z"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"updated_at"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2019-10-31T05:08:18.907Z"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"logo"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"https://bitholla.s3.ap-northeast-2.amazonaws.com/icon/XHT-Forus Platform-asset-01.svg"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"code"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"xht"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"is_public"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"meta"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"estimated_price"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">null</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"description"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">null</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"type"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"blockchain"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"network"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"eth"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"standard"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"erc-20"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"issuer"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"Forus Platform"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"withdrawal_fees"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"eth"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">20</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"trx"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">1</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"created_by"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">1</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"id"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">6</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"fullname"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"USD Tether"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"symbol"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"usdt"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"active"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"verified"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"allow_deposit"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"allow_withdrawal"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"withdrawal_fee"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">20</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"min"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.1</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"max"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">10000000</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"increment_unit"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.1</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"created_at"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2019-08-09T10:45:43.367Z"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"updated_at"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2021-04-20T03:02:48.635Z"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"logo"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"https://bitholla.s3.ap-northeast-2.amazonaws.com/exchange/icons/usdt."</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"code"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"usdt"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"is_public"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"meta"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"estimated_price"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">1</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"description"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">null</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"type"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"blockchain"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"network"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"eth,trx"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"standard"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"erc-20"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"issuer"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"Forus Platform"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"withdrawal_fees"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">null</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"created_by"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">1</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"pairs"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"xht-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"id"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">1</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"name"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"xht-usdt"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"pair_base"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"xht"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"pair_2"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"usdt"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"min_size"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.1</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"max_size"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">10000000</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"min_price"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.01</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"max_price"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">10000</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"increment_size"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.1</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"increment_price"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.0001</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"active"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"verified"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"code"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"xht-usdt"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"is_public"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"estimated_price"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.1</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"created_at"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2019-08-09T10:45:43.353Z"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"updated_at"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2019-08-09T10:45:43.353Z"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"created_by"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">1</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="p">}</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span><span class="p">}</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span></code></pre></div><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This endpoint retrieves system information for coins and pairs.</p><h3 id="http-request-2" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 15px; font-weight: bold; margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; margin-top: 2.5em; margin-bottom: 0.8em; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">HTTP Request</h3><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">GET https://app.foruspf.com/api/v2/constants</code></p><h2 id="kit" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 19px; font-weight: bold; margin-right: 836.5px; padding: 1.2em 28px; box-sizing: border-box; display: block; clear: both; margin-top: 4em; margin-bottom: 0px; border-top: 1px solid rgb(204, 204, 204); background-image: linear-gradient(rgba(255, 255, 255, 0.2), rgba(255, 255, 255, 0)); color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Kit</h2><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Request</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight shell tab-shell" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;">curl <span class="nt" style="color: rgb(249, 38, 114);">-X</span> GET <span class="s2" style="color: rgb(230, 219, 116);">"https://app.foruspf.com/api/v2/kit"</span>
</code></pre></div><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Response</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight json tab-json" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;"><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"meta"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"color"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"icons"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"links"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"title"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"Forus Platform"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"captcha"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"site_key"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">""</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"strings"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"api_name"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"Forus Platform"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"defaults"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"theme"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"dark"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"language"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"en"</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"features"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"interface"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"type"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"full"</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"user_meta"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"logo_image"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"https://bitholla-sandbox.s3.ap-northeast-2.amazonaws.com/exchange/Sandbox_Forus Platform/EXCHANGE_LOGO__dark.png"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"description"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"Forus Platform is a global cryptocurrency exchange for professional trading built based on Forus Platform Kit technology developed and managed by bitHolla. Not only it is open for trading but it also allows businesses and individuals to branch out and create their own exchange based on it in the Forus Platform Network. Forus Platform Token (XHT) is the native token of Forus Platform Network used as a collateral among exchanges."</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"injected_html"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"injected_values"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">[</span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"native_currency"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"usdt"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"setup_completed"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"valid_languages"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"en,fa,ko,ar,pt,ja,ru"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"new_user_is_activated"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"email_verification_required"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"info"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"name"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"Forus Platform"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"active"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"url"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"https://app.foruspf.com/api"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"is_trial"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">false</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"created_at"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2020-10-05T06:46:27.272Z"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"expiry"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2021-02-04T06:46:27.000Z"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"collateral_level"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"member"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"type"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"Cloud"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"plan"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"crypto"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"period"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"year"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"status"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"initialized"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="kc" style="color: rgb(102, 217, 239);">true</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="p">}</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span><span class="p">}</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span></code></pre></div><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This endpoint retrieves system kit configurations for the client.</p><h3 id="http-request-3" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 15px; font-weight: bold; margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; margin-top: 2.5em; margin-bottom: 0.8em; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">HTTP Request</h3><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">GET https://app.foruspf.com/api/v2/kit</code></p><h2 id="tiers" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 19px; font-weight: bold; margin-right: 836.5px; padding: 1.2em 28px; box-sizing: border-box; display: block; clear: both; margin-top: 4em; margin-bottom: 0px; border-top: 1px solid rgb(204, 204, 204); background-image: linear-gradient(rgba(255, 255, 255, 0.2), rgba(255, 255, 255, 0)); color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Tiers</h2><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Request</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight shell tab-shell" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;">curl <span class="nt" style="color: rgb(249, 38, 114);">-X</span> GET <span class="s2" style="color: rgb(230, 219, 116);">"https://app.foruspf.com/api/v2/tiers"</span>
</code></pre></div><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Response</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight json tab-json" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;"><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"1"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"id"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">1</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"name"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"Base Trader"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"icon"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">""</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"description"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"basic tier"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"deposit_limit"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"withdrawal_limit"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"fees"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"maker"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"xht-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.2</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"xmr-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.2</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"eth-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.2</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"btc-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.2</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"eth-btc"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.2</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"taker"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"xht-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.2</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"xmr-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.2</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"eth-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.2</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"btc-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.2</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"eth-btc"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.2</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">}</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"note"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">""</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"created_at"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2020-10-28T02:00:57.128Z"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"updated_at"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2021-01-13T15:42:30.615Z"</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"2"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"id"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">2</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"name"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"VIP Trader"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"icon"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">""</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"description"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"vip tier"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"deposit_limit"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"withdrawal_limit"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"fees"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"maker"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"xht-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"xmr-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"eth-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"btc-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"eth-btc"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="nl" style="color: rgb(249, 38, 114);">"taker"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"xht-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"xmr-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"eth-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"btc-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
                </span><span class="nl" style="color: rgb(249, 38, 114);">"eth-btc"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mi" style="color: rgb(174, 129, 255);">0</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">}</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"note"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">""</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"created_at"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2020-10-28T02:01:12.299Z"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"updated_at"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2021-01-07T08:21:15.300Z"</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span><span class="p">}</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span></code></pre></div><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This endpoint retrieves system tier levels for users.</p><h3 id="http-request-4" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 15px; font-weight: bold; margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; margin-top: 2.5em; margin-bottom: 0.8em; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">HTTP Request</h3><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">GET https://app.foruspf.com/api/v2/tiers</code></p><h2 id="ticker" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 19px; font-weight: bold; margin-right: 836.5px; padding: 1.2em 28px; box-sizing: border-box; display: block; clear: both; margin-top: 4em; margin-bottom: 0px; border-top: 1px solid rgb(204, 204, 204); background-image: linear-gradient(rgba(255, 255, 255, 0.2), rgba(255, 255, 255, 0)); color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Ticker</h2><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Request</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight shell tab-shell" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;">curl <span class="nt" style="color: rgb(249, 38, 114);">-X</span> GET <span class="s2" style="color: rgb(230, 219, 116);">"https://app.foruspf.com/api/v2/ticker?symbol=xht-usdt"</span>
</code></pre></div><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Response</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight json tab-json" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 836.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;"><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"open"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.54</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"close"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.54</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"high"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.54</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"low"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.54</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"last"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.54</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"volume"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">18653.3</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"timestamp"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2021-04-28T03:05:24.996Z"</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span><span class="p">}</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span></code></pre></div><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This endpoint retrieves ticker information for a pair.</p><h3 id="http-request-5" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 15px; font-weight: bold; margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; margin-top: 2.5em; margin-bottom: 0.8em; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">HTTP Request</h3><p style="margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">GET https://app.foruspf.com/api/v2/ticker?symbol=${symbol}</code></p><h3 id="parameters" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 15px; font-weight: bold; margin-right: 836.5px; padding: 0px 28px; box-sizing: border-box; display: block; margin-top: 2.5em; margin-bottom: 0.8em; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">PARAMETERS</h3>

Parameter | Type | Required/Optional | Description
-- | -- | -- | --
symbol | string | Required | The currency pair symbol (xht-usdt)

<!--EndFragment-->
</body>
</html>Introduction
All shell commands are CURL. You can read more about CURL [here](https://curl.haxx.se/).

Forus Platform provides a complete RESTful API for developers which allows full access to all the functionalities on the exchange. Forus Platform also support websocket for real-time updates.

These endpoints are categorized into public and private. Public endpoints allow you to access public information such as price ticker, orderbook etc while private endpoints require authentication and allow you to get your balance, active orders as well as placing orders.

We have language bindings in Shell with CURL and you can view code examples in the dark area on the right.

Authentication
To authorize, use this code:

# With shell, you can just pass the correct header with each request
curl -X POST
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  "api_endpoint_here"
Make sure to replace $API_KEY, $API_SIGNATURE, and $API_EXPIRES with your own key, signature, and expires values.

Forus Platform uses HMAC-SHA256 authentication for private user access to the API. HMAC-SHA256 takes a string and secret key (your api-secret) and outputs an encoded signature (your api-signature). The string being encoded should follow the format ${METHOD}${PATH}${api-expires}, where METHOD is the HTTP method of the request, PATH is the path of the request, and api-expires is a unix timestamp indicating when the request expires. If the request includes a body, the JSON body object should be appended to the string being encoded e.g. ${METHOD}${PATH}${api-expires}${JSON_BODY}. You can use an online [HMAC generator](https://www.freeformatter.com/hmac-generator.html) to generate the signature.

Examples of strings being encoded:

GET request to https://app.foruspf.com/api/v2/user/balance that expires at 1575516146
GET/v2/user/balance1575516146
POST request to https://app.foruspf.com/api/v2/order that expires at 1575516146 with body {"symbol":"btc-usdt","side":"buy","size":0.001,"type":"market"}
POST/v2/order1583284849{"symbol":"btc-usdt","side":"buy","size":0.001,"type":"market"}
You can register for a new Forus Platform api-key and api-secret in the [security section](https://app.foruspf.com/security) of app.foruspf.com.

Forus Platform expects api-key, api-signature, and api-expires to be included in all Private API requests to the server in the request header with the following format:

api-key: <API_KEY>
api-signature: <API_SIGNATURE>
api-expires: <API_EXPIRES>
 You must replace API_KEY, API_SIGNATURE, and API_EXPIRES with your own values.

Public
Health
Request

curl -X GET "https://app.foruspf.com/api/v2/health"
Response

{
    "name": "Forus Platform",
    "version": "2.1.0",
    "host": "https://app.foruspf.com/api",
    "basePath": "/v2"
}
This endpoint retrieves the exchange's basic information and checks its health.

HTTP Request
GET https://app.foruspf.com/api/v2/health

Constants
Request

curl -X GET "https://app.foruspf.com/api/v2/constants"
Response

{
    "coins": {
        "xht": {
            "id": 1,
            "fullname": "Forus Platform Token",
            "symbol": "xht",
            "active": true,
            "verified": true,
            "allow_deposit": true,
            "allow_withdrawal": true,
            "withdrawal_fee": 20,
            "min": 1,
            "max": 1000000,
            "increment_unit": 1,
            "created_at": "2019-08-09T10:45:43.367Z",
            "updated_at": "2019-10-31T05:08:18.907Z",
            "logo": "https://bitholla.s3.ap-northeast-2.amazonaws.com/icon/XHT-Forus Platform-asset-01.svg",
            "code": "xht",
            "is_public": true,
            "meta": {},
            "estimated_price": null,
            "description": null,
            "type": "blockchain",
            "network": "eth",
            "standard": "erc-20",
            "issuer": "Forus Platform",
            "withdrawal_fees": {
                "eth": 20,
                "trx": 1
            },
            "created_by": 1
        },
        "usdt": {
            "id": 6,
            "fullname": "USD Tether",
            "symbol": "usdt",
            "active": true,
            "verified": true,
            "allow_deposit": true,
            "allow_withdrawal": true,
            "withdrawal_fee": 20,
            "min": 0.1,
            "max": 10000000,
            "increment_unit": 0.1,
            "created_at": "2019-08-09T10:45:43.367Z",
            "updated_at": "2021-04-20T03:02:48.635Z",
            "logo": "https://bitholla.s3.ap-northeast-2.amazonaws.com/exchange/icons/usdt.",
            "code": "usdt",
            "is_public": true,
            "meta": {},
            "estimated_price": 1,
            "description": null,
            "type": "blockchain",
            "network": "eth,trx",
            "standard": "erc-20",
            "issuer": "Forus Platform",
            "withdrawal_fees": null,
            "created_by": 1
        },
        ...
    },
    "pairs": {
        "xht-usdt": {
            "id": 1,
            "name": "xht-usdt",
            "pair_base": "xht",
            "pair_2": "usdt",
            "min_size": 0.1,
            "max_size": 10000000,
            "min_price": 0.01,
            "max_price": 10000,
            "increment_size": 0.1,
            "increment_price": 0.0001,
            "active": true,
            "verified": true,
            "code": "xht-usdt",
            "is_public": true,
            "estimated_price": 0.1,
            "created_at": "2019-08-09T10:45:43.353Z",
            "updated_at": "2019-08-09T10:45:43.353Z",
            "created_by": 1
        },
        ...
    }
}
This endpoint retrieves system information for coins and pairs.

HTTP Request
GET https://app.foruspf.com/api/v2/constants

Kit
Request

curl -X GET "https://app.foruspf.com/api/v2/kit"
Response

{
    "meta": {...},
    "color": {...},
    "icons": {...},
    "links": {...},
    "title": "Forus Platform",
    "captcha": {
        "site_key": ""
    },
    "strings": {...},
    "api_name": "Forus Platform",
    "defaults": {
        "theme": "dark",
        "language": "en"
    },
    "features": {...},
    "interface": {
        "type": "full"
    },
    "user_meta": {...},
    "logo_image": "https://bitholla-sandbox.s3.ap-northeast-2.amazonaws.com/exchange/Sandbox_Forus Platform/EXCHANGE_LOGO__dark.png",
    "description": "Forus Platform is a global cryptocurrency exchange for professional trading built based on Forus Platform Kit technology developed and managed by bitHolla. Not only it is open for trading but it also allows businesses and individuals to branch out and create their own exchange based on it in the Forus Platform Network. Forus Platform Token (XHT) is the native token of Forus Platform Network used as a collateral among exchanges.",
    "injected_html": {...},
    "injected_values": [...],
    "native_currency": "usdt",
    "setup_completed": true,
    "valid_languages": "en,fa,ko,ar,pt,ja,ru",
    "new_user_is_activated": true,
    "email_verification_required": true,
    "info": {
        "name": "Forus Platform",
        "active": true,
        "url": "https://app.foruspf.com/api",
        "is_trial": false,
        "created_at": "2020-10-05T06:46:27.272Z",
        "expiry": "2021-02-04T06:46:27.000Z",
        "collateral_level": "member",
        "type": "Cloud",
        "plan": "crypto",
        "period": "year",
        "status": true,
        "initialized": true
    }
}
This endpoint retrieves system kit configurations for the client.

HTTP Request
GET https://app.foruspf.com/api/v2/kit

Tiers
Request

curl -X GET "https://app.foruspf.com/api/v2/tiers"
Response

{
    "1": {
        "id": 1,
        "name": "Base Trader",
        "icon": "",
        "description": "basic tier",
        "deposit_limit": 0,
        "withdrawal_limit": 0,
        "fees": {
            "maker": {
                "xht-usdt": 0.2,
                "xmr-usdt": 0.2,
                "eth-usdt": 0.2,
                "btc-usdt": 0.2,
                "eth-btc": 0.2
            },
            "taker": {
                "xht-usdt": 0.2,
                "xmr-usdt": 0.2,
                "eth-usdt": 0.2,
                "btc-usdt": 0.2,
                "eth-btc": 0.2
            }
        },
        "note": "",
        "created_at": "2020-10-28T02:00:57.128Z",
        "updated_at": "2021-01-13T15:42:30.615Z"
    },
    "2": {
        "id": 2,
        "name": "VIP Trader",
        "icon": "",
        "description": "vip tier",
        "deposit_limit": 0,
        "withdrawal_limit": 0,
        "fees": {
            "maker": {
                "xht-usdt": 0,
                "xmr-usdt": 0,
                "eth-usdt": 0,
                "btc-usdt": 0,
                "eth-btc": 0
            },
            "taker": {
                "xht-usdt": 0,
                "xmr-usdt": 0,
                "eth-usdt": 0,
                "btc-usdt": 0,
                "eth-btc": 0
            }
        },
        "note": "",
        "created_at": "2020-10-28T02:01:12.299Z",
        "updated_at": "2021-01-07T08:21:15.300Z"
    },
    ...
}
This endpoint retrieves system tier levels for users.

HTTP Request
GET https://app.foruspf.com/api/v2/tiers

Ticker
Request

curl -X GET "https://app.foruspf.com/api/v2/ticker?symbol=xht-usdt"
Response

{
    "open": 0.54,
    "close": 0.54,
    "high": 0.54,
    "low": 0.54,
    "last": 0.54,
    "volume": 18653.3,
    "timestamp": "2021-04-28T03:05:24.996Z"
}
This endpoint retrieves ticker information for a pair.

HTTP Request
GET https://app.foruspf.com/api/v2/ticker?symbol=${symbol}

PARAMETERS
Parameter	Type	Required/Optional	Description
symbol	string	Required	The currency pair symbol (xht-usdt)

<html>
<body>
<!--StartFragment--><h2 id="tickers" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 19px; font-weight: bold; margin-right: 355.5px; padding: 1.2em 28px; box-sizing: border-box; display: block; clear: both; margin-top: 4em; margin-bottom: 0px; border-top: 1px solid rgb(204, 204, 204); background-image: linear-gradient(rgba(255, 255, 255, 0.2), rgba(255, 255, 255, 0)); color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Tickers</h2><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 355.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Request</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight shell tab-shell" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 355.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;">curl <span class="nt" style="color: rgb(249, 38, 114);">-X</span> GET <span class="s2" style="color: rgb(230, 219, 116);">"https://api.hollaex.com/v2/tickers"</span>
</code></pre></div><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 355.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Response</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight json tab-json" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 355.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;"><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"xht-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"time"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2021-04-27T03:05:41.012Z"</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"open"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.54</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"close"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.54</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"high"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.54</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"low"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.54</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"last"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">0.54</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"volume"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="mf" style="color: rgb(174, 129, 255);">18653.3</span><span class="p">,</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"symbol"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"xht-usdt"</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="p">},</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="err" style="color: rgb(150, 0, 80);">...</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span><span class="p">}</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span></code></pre></div><p style="margin-right: 355.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This endpoint retrieves ticker information for all pairs.</p><h3 id="http-request-6" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 15px; font-weight: bold; margin-right: 355.5px; padding: 0px 28px; box-sizing: border-box; display: block; margin-top: 2.5em; margin-bottom: 0.8em; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">HTTP Request</h3><p style="margin-right: 355.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">GET https://api.hollaex.com/v2/tickers</code></p><h2 id="orderbook" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 19px; font-weight: bold; margin-right: 355.5px; padding: 1.2em 28px; box-sizing: border-box; display: block; clear: both; margin-top: 4em; margin-bottom: 0px; border-top: 1px solid rgb(204, 204, 204); background-image: linear-gradient(rgba(255, 255, 255, 0.2), rgba(255, 255, 255, 0)); color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Orderbook</h2><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 355.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Request</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight shell tab-shell" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 355.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;">curl <span class="nt" style="color: rgb(249, 38, 114);">-X</span> GET <span class="s2" style="color: rgb(230, 219, 116);">"https://api.hollaex.com/v2/orderbook?symbol=xht-usdt"</span>
</code></pre></div><blockquote style="background-color: rgb(30, 34, 36); color: rgb(255, 255, 255); margin: 0px; width: 355.5px; float: right; clear: right; box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="line-height: 1.6; margin: 0px; background-color: rgb(25, 29, 31); padding: 13px 2em; color: rgb(238, 238, 238);">Response</p></blockquote><div class="highlight" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); clear: none; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="highlight json tab-json" style="overflow: auto; font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; color: rgb(255, 255, 255); background-color: rgb(30, 34, 36); line-height: 1.5; margin: 0px; width: 355.5px; float: right; clear: right; box-sizing: border-box; padding: 2em 28px;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: transparent; padding: 0px; border-radius: 3px;"><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="nl" style="color: rgb(249, 38, 114);">"xht-usdt"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">{</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"bids"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">[</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.212</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">8</span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.21</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">5</span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.208</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">15</span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.206</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">583</span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.205</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">1000</span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.204</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">1000</span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.203</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">1000</span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.202</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">1000</span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.201</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">1000</span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.2</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">1000</span><span class="p">]</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"asks"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="p">[</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.23</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">45</span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.24</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">824</span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
            </span><span class="p">[</span><span class="mf" style="color: rgb(174, 129, 255);">0.248</span><span class="p">,</span><span class="mi" style="color: rgb(174, 129, 255);">10</span><span class="p">]</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="p">],</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
        </span><span class="nl" style="color: rgb(249, 38, 114);">"timestamp"</span><span class="p">:</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);"> </span><span class="s2" style="color: rgb(230, 219, 116);">"2018-03-02T21:36:29.395Z"</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
    </span><span class="p">}</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span><span class="p">}</span><span class="w" style="color: rgb(255, 255, 255); background-color: rgb(30, 34, 36);">
</span></code></pre></div><p style="margin-right: 355.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This endpoint retrieves 10 level bids and 10 level asks of the orderbook for a symbol.</p><h3 id="http-request-7" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 15px; font-weight: bold; margin-right: 355.5px; padding: 0px 28px; box-sizing: border-box; display: block; margin-top: 2.5em; margin-bottom: 0.8em; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">HTTP Request</h3><p style="margin-right: 355.5px; padding: 0px 28px; box-sizing: border-box; display: block; line-height: 1.6; margin-top: 0px; color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, Menlo, Monaco, &quot;Lucida Console&quot;, &quot;Liberation Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Bitstream Vera Sans Mono&quot;, &quot;Courier New&quot;, monospace, serif; font-size: 12px; line-height: 1.5; word-break: break-all; hyphens: auto; background-color: rgba(0, 0, 0, 0.05); padding: 3px; border-radius: 3px;">GET https://api.hollaex.com/v2/orderbook?symbol=${symbol}</code></p><h3 id="parameters-2" style="font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 15px; font-weight: bold; margin-right: 355.5px; padding: 0px 28px; box-sizing: border-box; display: block; margin-top: 2.5em; margin-bottom: 0.8em; color: rgb(51, 51, 51); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(243, 247, 249); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">PARAMETERS</h3>

Parameter | Type | Required/Optional | Description
-- | -- | -- | --
symbol | string | Required | The currency pair symbol (xht-usdt, etc.)

<!--EndFragment-->
</body>
</html>Tickers
Request

curl -X GET "https://api.hollaex.com/v2/tickers"
Response

{
    "xht-usdt": {
        "time": "2021-04-27T03:05:41.012Z",
        "open": 0.54,
        "close": 0.54,
        "high": 0.54,
        "low": 0.54,
        "last": 0.54,
        "volume": 18653.3,
        "symbol": "xht-usdt"
    },
    ...
}
This endpoint retrieves ticker information for all pairs.

HTTP Request
GET https://api.hollaex.com/v2/tickers

Orderbook
Request

curl -X GET "https://api.hollaex.com/v2/orderbook?symbol=xht-usdt"
Response

{
    "xht-usdt": {
        "bids": [
            [0.212,8],
            [0.21,5],
            [0.208,15],
            [0.206,583],
            [0.205,1000],
            [0.204,1000],
            [0.203,1000],
            [0.202,1000],
            [0.201,1000],
            [0.2,1000]
        ],
        "asks": [
            [0.23,45],
            [0.24,824],
            [0.248,10]
        ],
        "timestamp": "2018-03-02T21:36:29.395Z"
    }
}
This endpoint retrieves 10 level bids and 10 level asks of the orderbook for a symbol.

HTTP Request
GET https://api.hollaex.com/v2/orderbook?symbol=${symbol}

PARAMETERS
Parameter	Type	Required/Optional	Description
symbol	string	Required	The currency pair symbol (xht-usdt, etc.)
Orderbooks
Request

curl -X GET "https://api.hollaex.com/v2/orderbooks"
Response

{
    "xht-usdt": {
        "bids": [...],
        "asks": [...],
        "timestamp": "2018-03-02T21:36:29.395Z"
    },
    "btc-usdt": {
        "bids": [...],
        "asks": [...],
        "timestamp": "2018-03-02T21:36:29.395Z"
    },
    ...
}
This endpoint retrieves 10 level bids and 10 level asks of the orderbook for all symbols.

HTTP Request
GET https://api.hollaex.com/v2/orderbooks

Trades
Request

curl -X GET "https://api.hollaex.com/v2/trades?symbol=xht-usdt"
Response

{
    "xht-usdt": [
        {
            "size": 10,
            "price": 0.2,
            "side": "buy",
            "timestamp": "2018-03-23T04:00:20.744Z"
        },
        {
            "size": 5,
            "price": 0.21,
            "side": "buy",
            "timestamp": "2018-03-23T03:32:38.927Z"
        },
        {
            "size": 5,
            "price": 0.23,
            "side": "sell",
            "timestamp": "2018-03-23T03:13:42.361Z"
        }
    ],
    ...
}
This endpoint retrieves the last 30 trades.

HTTP Request
GET https://api.hollaex.com/v2/trades

PARAMETERS
Parameter	Type	Required/Optional	Description
symbol	string	Optional	The currency pair symbol (xht-usdt, etc.)
Chart
Request

curl -X GET "https://api.hollaex.com/v2/chart?symbol=xht-usdt&resolution=1D&from=1616987453&to=1619579513"
Response

[
    {
        "time": "2021-04-14T00:00:00.000Z",
        "close": 0.25,
        "high": 0.21,
        "low": 0.25,
        "open": 0.21,
        "symbol": "xht-usdt",
        "volume": 204.2
    },
    {
        "time": "2021-04-19T00:00:00.000Z",
        "close": 0.25,
        "high": 0.25,
        "low": 0.25,
        "open": 0.25,
        "symbol": "xht-usdt",
        "volume": 437.8
    },
    ...
]
This endpoint retrieves a trading pair's trade history HOLCV.

HTTP Request
GET https://api.hollaex.com/v2/chart?symbol=${symbol}&resolution=${resolution}&from=${from}&to=${to}

PARAMETERS
Parameter	Type	Required/Optional	Description
symbol	string	Required	Symbol to get
resolution	string	Required	Time interval resolution (15, 60, 240, 1D, 1W)
from	string	Required	Beginning UNIX timestamp
to	string	Required	Ending UNIX timestamp
Charts
Request

curl -X GET "https://api.hollaex.com/v2/charts?resolution=1D&from=1551663947&to=1582768007"
Response

{
    "xht-usdt": [
        {
            "time": "2020-01-01T00:00:00.000Z",
            "close": 0.2,
            "high": 0.23,
            "low": 0.2,
            "open": 0.23,
            "symbol": "xht-usdt",
            "volume": 13538
        },
        {
            "time": "2020-01-02T00:00:00.000Z",
            "close": 0.2,
            "high": 0.2,
            "low": 0.2,
            "open": 0.2,
            "symbol": "xht-usdt",
            "volume": 54
        },
        {
            "time": "2020-01-03T00:00:00.000Z",
            "close": 0.2,
            "high": 0.201,
            "low": 0.2,
            "open": 0.2,
            "symbol": "xht-usdt",
            "volume": 25982
        },
        ...
    ],
    "btc-usdt": [...],
    ...
}
This endpoint retrieves trade history HOLCV for all pairs.

HTTP Request
GET https://api.hollaex.com/v2/charts?resolution=${resolution}&from=${from}&to=${to}

PARAMETERS
Parameter	Type	Required/Optional	Description
resolution	string	Required	Time interval resolution (15, 60, 240, 1D, 1W)
from	string	Required	Beginning UNIX timestamp
to	string	Required	Ending UNIX timestamp
Private
 You must replace API_KEY, API_SIGNATURE, and API_EXPIRES with your own values in the header of all private http requests. Refer to the [authentication section](https://apidocs.hollaex.com/?shell#authentication) above to learn more.
Get User
Request

curl -X GET
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  "https://api.hollaex.com/v2/user"
Response

{
    "id": 1,
    "email": "fight@club.com",
    "full_name": "Tyler Durden",
    "gender": true,
    "nationality": "USA",
    "dob": "2017-07-21T17:32:28.000Z",
    "phone_number": "",
    "address": {
        "city": "Bradford",
        "address": "537 Paper Street",
        "country": "USA",
        "postal_code": "19808"
    },
    "id_data": {
        "type": "passport",
        "number": "999",
        "issued_date": "2017-07-21T17:32:28.000Z",
        "expiration_date": "2017-07-21T17:32:28.000Z"
    },
    "bank_account": [...],
    "crypto_wallet": {},
    "verification_level": 2,
    "email_verified": true,
    "otp_enabled": false,
    "activated": true,
    "username": "narrator",
    "affiliation_code": "STRING",
    "settings": {
        "chat": {
            "set_username": true
        },
        "risk": {
            "popup_warning": true,
            "order_portfolio_percentage": 90
        },
        "audio": {
            "all": true,
            "order_placed": true,
            "public_trade": true,
            "click_amounts": true,
            "order_canceled": true,
            "order_completed": true,
            "quick_trade_success": true,
            "quick_trade_timeout": true,
            "get_quote_quick_trade": true,
            "order_partially_completed": true
        },
        "language": "en",
        "interface": {
            "theme": "dark",
            "order_book_levels": 20
        },
        "notification": {
            "popup_order_completed": false,
            "popup_order_confirmation": false,
            "popup_order_partially_filled": false
        }
    },
    "affiliation_rate": 0,
    "network_id": 90,
    "created_at": "2020-10-06T11:01:46.715Z",
    "updated_at": "2021-02-16T07:48:03.108Z",
    "balance": {
        "usdt_balance": 0,
        "usdt_available": 0,
        "xht_balance": 0,
        "xht_available": 0,
        ...,
        "updated_at": "2021-02-16T05:48:28.014Z"
    },
    "wallet": [
        {
            "currency": "xht",
            "address": "0xb9b424250b1d5025f69d5c099b7a90f0a0a9c275",
            "network": "eth",
            "standard": null,
            "is_valid": true,
            "created_at": "2021-04-07T07:23:33.212Z"
        },
        {
            "currency": "usdt",
            "address": "0xb9b424250b1d5025f69d5c099b7a90f0a0a9c275",
            "network": "eth",
            "standard": null,
            "is_valid": true,
            "created_at": "2021-04-22T13:46:54.014Z"
        },
        ...
    ]
}
This endpoint gets user's information, wallet address as well as his balance.

HTTP Request
GET https://api.hollaex.com/v2/user

Get Balance
Request

curl -X GET
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  "https://api.hollaex.com/v2/user/balance"
Response

{
    "xht_balance": 0,
    "xht_available": 0,
    "usdt_balance": 0,
    "usdt_available": 0,
    ...
    "updated_at": "2018-03-23T04:14:08.705Z"
}
This endpoint gets a user's balance.

HTTP Request
GET https://api.hollaex.com/v2/user/balance

Get Deposits
Request

curl -X GET
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  "https://api.hollaex.com/v2/user/deposits"
Response

{
    "count": 1,
    "data": [
        {
            "id": 229,
            "amount": 1,
            "fee": 0,
            "address": "string",
            "transaction_id": "string",
            "status": true,
            "dismissed": false,
            "rejected": false,
            "processing": false,
            "waiting": false,
            "description": "",
            "type": "deposit",
            "currency": "usdt",
            "network": "eth",
            "created_at": "2021-02-16T05:48:28.011Z",
            "updated_at": "2021-02-16T05:48:28.011Z",
            "user_id": 90
        }
    ]
}
This endpoint displays user's deposits

HTTP Request
GET https://api.hollaex.com/v2/user/deposits

PARAMETERS
Parameter	Type	Required/Optional	Description
currency	string	Optional	The currency pair symbol
limit	number	Optional	Number of elements to return. Default: 50. Maximun: 100
page	number	Optional	Page of data to retrieve
order_by	string	Optional	Field to order data
order	string	Optional	asc or desc
transaction_id	string	Optional	Get deposits with this transaction ID
address	string	Optional	Get deposits made to this address
status	boolean	Optional	Completed status of deposits to get
dismissed	boolean	Optional	Dismissed status of deposits to get
rejected	boolean	Optional	Rejected status of deposits to get
processing	boolean	Optional	Processing status of deposits to get
waiting	boolean	Optional	Waiting status of deposits to get
start_date	date-time	Optional	Starting date of queried data in ISO 8601 format
end_date	date-time	Optional	Ending date of queried data in ISO 8601 format
format	string	Optional	Pass value csv to download csv file
Get Withdrawals
Request

curl -X GET
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  "https://api.hollaex.com/v2/user/withdrawals"
Response

{
    "count": 1,
    "data": [
        {
            "id": 224,
            "amount": 1,
            "fee": 0,
            "address": "string",
            "transaction_id": "string",
            "status": true,
            "dismissed": false,
            "rejected": false,
            "processing": false,
            "waiting": false,
            "description": "",
            "type": "withdrawal",
            "currency": "usdt",
            "network": "eth",
            "created_at": "2021-02-15T02:36:47.167Z",
            "updated_at": "2021-02-15T02:36:47.167Z",
            "user_id": 90
        }
    ]
}
This endpoint displays user's withdrawals

HTTP Request
GET https://api.hollaex.com/v2/user/withdrawals

PARAMETERS
Parameter	Type	Required/Optional	Description
currency	string	Optional	The currency pair symbol (xht-usdt)
limit	number	Optional	Number of elements to return. Default: 50. Maximun: 100
page	number	Optional	Page of data to retrieve
order_by	string	Optional	Field to order data
order	string	Optional	asc or desc
transaction_id	string	Optional	Get withdrawals with this transaction ID
address	string	Optional	Get withdrawals made to this address
status	boolean	Optional	Completed status of withdrawals to get
dismissed	boolean	Optional	Dismissed status of withdrawals to get
rejected	boolean	Optional	Rejected status of withdrawals to get
processing	boolean	Optional	Processing status of withdrawals to get
waiting	boolean	Optional	Waiting status of withdrawals to get
start_date	date-time	Optional	Starting date of queried data in ISO 8601 format
end_date	date-time	Optional	Ending date of queried data i ISO 8601 format
format	string	Optional	Pass value csv to download csv file
Get Withdrawal Fee
Request

curl -X GET
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  "https://api.hollaex.com/v2/user/withdrawal/fee?symbol=$symbol"
Response

{
    "fee": 0.001
}
This endpoint gets the withdrawal fee for a certain currency

HTTP Request
GET https://api.hollaex.com/v2/user/withdrawal/fee?currency=${currency}

PARAMETERS
Parameter	Type	Required/Optional	Description
currency	string	Required	The desired currency e.g. xht
Withdrawal
Request

curl -X POST
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  -H "Content-Type: application/json"
  -d '{"currency":$currency,"amount":$amount,"address":$address}'
  "https://api.hollaex.com/v2/user/withdrawal"
Response

{
    "message": "Withdrawal request is in the queue and will be processed.",
    "id": 1000,
    "transaction_id": "d696dd5d-3226-4662-8d86-3da3d8eb68ff",
    "amount": 1,
    "currency": "xht",
    "fee": 20,
    "fee_coin": "xht"
}
This endpoint directly creates a withdrawal for the user, only available via HMAC tokens with the withdrawal permission.

HTTP Request
POST https://api.hollaex.com/v2/user/withdrawal

PARAMETERS
Parameter	Type	Required/Optional	Description
currency	string	Required	The desired currency e.g. xht
amount	number	Required	The amount to withdrawal e.g. 5
address	string	Required	The recipient wallet's address
network	string	Optional	Network of currency being withdrawn if there are multiple networks for currency
Get Trades
Request

curl -X GET
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  "https://api.hollaex.com/v2/user/trades"
Response

{
    "count": 1,
    "data": [
        {
            "side": "sell",
            "symbol": "xht-usdt",
            "size": 0.1,
            "price": 0.15,
            "timestamp": "2021-02-15T07:34:34.203Z",
            "order_id": "string",
            "fee": 0.2,
            "fee_coin": "usdt"
        }
    ]
}
This endpoint displays user's trades

HTTP Request
GET https://api.hollaex.com/v2/user/trades

PARAMETERS
Parameter	Type	Required/Optional	Description
symbol	string	Optional	The currency pair symbol
limit	number	Optional	Number of elements to return. Default: 50. Maximun: 100
page	number	Optional	Page of data to retrieve
order_by	string	Optional	Field to order data
order	string	Optional	asc or desc
start_date	date-time	Optional	Starting date of queried data in ISO 8601 format
end_date	date-time	Optional	Ending date of queried data in ISO 8601 format
format	string	Optional	Pass value csv to download csv file
Get All Orders
Request

curl -X GET
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  "https://api.hollaex.com/v2/orders"
Response

{
    "count": 1,
    "data": [
        {
            "id": "string",
            "side": "sell",
            "symbol": "xht-usdt",
            "size": 0.1,
            "filled": 0,
            "stop": null,
            "fee": 0,
            "fee_coin": "usdt",
            "type": "limit",
            "price": 1.09,
            "status": "new",
            "created_by": 116,
            "created_at": "2021-02-17T02:32:38.910Z",
            "updated_at": "2021-02-17T02:32:38.910Z",
            "User": {
                "id": 116,
                "email": "fight@club.com",
                "username": "narrator",
                "exchange_id": 176
            }
        }
    ]
}
This endpoint gets all active orders placed by the user

HTTP Request
GET https://api.hollaex.com/v2/orders

PARAMETERS
Parameter	Type	Required/Optional	Description
symbol	string	Optional	The currency pair symbol
side	string	Optional	Side of orders to query (buy, sell)
open	boolean	Optional	Open status of order
limit	number	Optional	Number of elements to return. Default: 50. Maximun: 100
page	number	Optional	Page of data to retrieve
order_by	string	Optional	Field to order data
order	string	Optional	asc or desc
start_date	date-time	Optional	Starting date of queried data in ISO 8601 format
end_date	date-time	Optional	Ending date of queried data in ISO 8601 format
Get Order
Request

curl -X GET
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  "https://api.hollaex.com/v2/order?$order_id"
Response

{
    "id": "string",
    "side": "sell",
    "symbol": "xht-usdt",
    "size": 0.1,
    "filled": 0,
    "stop": null,
    "fee": 0,
    "fee_coin": "usdt",
    "type": "limit",
    "price": 1.09,
    "status": "new",
    "created_by": 116,
    "created_at": "2021-02-17T02:32:38.910Z",
    "updated_at": "2021-02-17T02:32:38.910Z"
}
This endpoint gets an order by its id.

HTTP Request
GET https://api.hollaex.com/v2/order?order_id=${order_id}

PARAMETERS
Parameter	Type	Required/Optional	Description
order_id	string	Required	Order unique Id
Create Order
Request

curl -X POST
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  -H "Content-Type: application/json"
  -d '{"symbol":$symbol,"side":$side,"size":$size,"type":$type,"price":$price}'
  "https://api.hollaex.com/v2/order"
Response

{
    "fee": 0,
    "meta": {},
    "symbol": "xht-usdt",
    "side": "sell",
    "size": 0.1,
    "type": "limit",
    "price": 1,
    "fee_structure": {
        "maker": 0.2,
        "taker": 0.2
    },
    "fee_coin": "usdt",
    "id": "string",
    "created_by": 116,
    "filled": 0,
    "status": "new",
    "updated_at": "2021-02-17T03:03:19.231Z",
    "created_at": "2021-02-17T03:03:19.231Z",
    "stop": null
}
This endpoint places an order for the user

HTTP Request
POST https://api.hollaex.com/v2/order

PARAMETERS
Parameter	Type	Required/Optional	Description
symbol	string	Required	The currency pair symbol (xht-usdt)
side	string	Required	buy or sell order
size	number	Required	The amount of the order
type	string	Required	limit or market order type
price	number	Required if limit order	Only should be used when type is limit
stop	number	Optional	Stop price of order
meta	object	Optional	Object with other options
meta.post_only	boolean	Optional	Set to true if order should only be made if market maker
meta.note	string	Optional	Additional note to add to order data
Cancel All Orders
Request

curl -X DELETE
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  "https://api.hollaex.com/v2/order/all?symbol=xht-usdt"
Response

[
    {
        "created_by": 116,
        "side": "sell",
        "type": "limit",
        "size": 0.1,
        "price": 1,
        "created_at": "2021-02-17T03:04:59.607Z",
        "updated_at": "2021-02-17T03:05:02.945Z",
        "symbol": "xht-usdt",
        "filled": 0,
        "stop": null,
        "status": "canceled",
        "fee": 0,
        "fee_coin": "usdt",
        "meta": {},
        "id": "string",
        "fee_structure": {
            "maker": 0.2,
            "taker": 0.2
        }
    },
    ...
]
This endpoint cancels all orders of the same currency pair symbol, placed by the user.

HTTP Request
DELETE https://api.hollaex.com/v2/order/all

PARAMETERS
Parameter	Type	Required/Optional	Description
symbol	string	Required	The currency pair symbol
Cancel Order
Request

curl -X GET
  -H "api-key: $API_KEY"
  -H "api-signature: $API_SIGNATURE"
  -H "api-expires: $API_EXPIRES"
  "https://api.hollaex.com/v2/order?order_id=$order_id"
Response

{
    "created_by": 116,
    "side": "buy",
    "type": "limit",
    "size": 2,
    "price": 1,
    "created_at": "2021-02-17T03:07:36.244Z",
    "updated_at": "2021-02-17T03:07:52.683Z",
    "symbol": "xht-usdt",
    "filled": 0,
    "stop": null,
    "status": "canceled",
    "fee": 0,
    "fee_coin": "xht",
    "meta": {},
    "id": "string",
    "fee_structure": {
        "maker": 0.2,
        "taker": 0.2
    }
}
This endpoint cancels an order by getting its id

HTTP Request
DELETE https://api.hollaex.com/v2/order?order_id=${order_id}

PARAMETERS
Parameter	Type	Required/Optional	Description
order_id	string	Required	Specific order unique Id
TradingView
HollaEx fully supports the TradingView UDF API.

Config
Request

curl -X GET "https://api.hollaex.com/v2/udf/config"
Response

{
    "supported_resolutions": [
        "60",
        "1D"
    ],
    "supports_group_request": false,
    "supports_marks": false,
    "supports_search": true,
    "supports_timescale_marks": false
}
This endpoint retrieves the TradingView UDF config.

HTTP Request
GET https://api.hollaex.com/v2/udf/config

History
Request

curl -X GET "https://api.hollaex.com/v2/udf/history?symbol=xht-usdt&resolution=1D&from=1551663947&to=1582768007"
Response

{
    "c": [...],
    "h": [...],
    "l": [...],
    "o": [...],
    "v": [...],
    "s": "ok"
}
This endpoint retrieves the TradigView UDF history HOLCV.

HTTP Request
GET https://api.hollaex.com/v2/udf/history?symbol=${symbol}&resolution=${resolution}&from=${from}&to=${to}

PARAMETERS
Parameter	Type	Required/Optional	Description
symbol	string	Required	The currency pair symbol (xht-usdt, etc.)
resolution	string	Required	Time interval resolution (1D, 60, etc.)
from	string	Required	Beginning UNIX timestamp
to	string	Required	Ending UNIX timestamp
Symbols
Request

curl -X GET "https://api.hollaex.com/v2/udf/symbols?symbol=xht-usdt"
Response

{
    "name": "bitHolla",
    "ticker": "xht-usdt",
    "exchange": "HollaEx",
    "has_intraday": true,
    "has_daily": true,
    "has_weekly_and_monthly": true,
    "session": "24x7",
    "regular_session": "24x7",
    "pricescale": 1,
    "volume_precision": 2,
    "has_empty_bars": true
}
This endpoint retrieves system a TradingView UDF symbol.

HTTP Request
GET https://api.hollaex.com/v2/udf/symbols?symbol=${symbol}

PARAMETERS
Parameter	Type	Required/Optional	Description
symbol	string	Required	The currency pair symbol (xht-usdt, etc.)
Websocket
Connection to public and private channels are available through the path https://api.hollaex.com/stream. HollaEx Exchanges can be connected to using any websocket libraries. For this documentation, we will use the library [ws](https://apidocs.hollaex.com/'https://github.com/websockets/ws').

Connecting
Connection


    const WebSocket = require('ws');

    // Public
    const client = new WebSocket('https://api.hollaex.com/stream');

    // Private Bearer
    const client = new WebSocket(`https://api.hollaex.com/stream?authorization=Bearer%20${TOKEN}`);

    // Private HMAC
    const client = new WebSocket(`https://api.hollaex.com/stream?api-key=${API-KEY}&api-signature=${API-SIGNATURE}&api-expires=${API-EXPIRES}`);

    client.on('open', () => {
        // Ping message to keep connection alive
        setInterval(() => {
            client.send(
                JSON.stringify({
                    op: 'ping'
                })
            )
        })
    }, 30000);

Connection for public events does not require authentication while private events do. Users can use Bearer or HMAC authentication. For HMAC, the method is CONNECT and the path is /stream. Refer to the [Authentication](https://apidocs.hollaex.com/'#Authentication') section for more information on HMAC-SHA256.

Websocket connections will disconnect if a message is not sent within one minute. To keep a connection alive, you can sent a ping message every ~30 seconds.

PATH
https://api.hollaex.com/stream

PARAMETERS
Parameter	Type	Required/Optional	Description
authorization (Bearer)	string	Optional	A bearer token required to subscribe to private events.
api-key (HMAC)	string	Optional	Your exchange api-key
api-signature (HMAC)	string	Optional	An api-signature created using HMAC SHA256
api-expires (HMAC)	string	Optional	Expiry time of request
Sending/Receiving Messages
Connection


    client.send(
        JSON.stringify({
            op: OPERATION,
            args: [EVENTS]
        })
    );

    client.on('message', (data) => {
        data = JSON.parse(data);
        console.log(data);
    })

Operations
Operation	Description
subscribe	Subscribe to events.
unsubscribe	Unsubscribe to events.
ping	Ping-pong message for keeping connections alive.
Events
Events	Description
orderbook	Public event for orderbook updates.
trades	Public event for trade updates.
order	Private event for user order updates.
wallet	Private even for wallet balance updates.
Public Events
Connection


    client.on('open', () => {

        // Subscribe
        client.send(
            JSON.stringify({
                op: 'subscribe',
                args: ['orderbook', 'trades']
            })
        );

        // On message
        client.on('message', (data) => {
            console.log(JSON.parse(data));
        });

        // Unsubscribe
        client.send(
            JSON.stringify({
                op: 'unsubscribe',
                args: ['orderbook', 'trades']
            })
        );
    })

EVENTS
The public events you can subscribe to are:

Event	Description
orderbook	Notification with orderbook symbol and data update. To subscribe to a specific pair, you can pass the pair after a colon. Ex: orderbook:xht-usdt.
trades	Notification with trade data. To subscribe to a specific pair, you can pass the pair after a colon. Ex: trades:xht-usdt.
Public Updates
orderbook


{
    "topic": "orderbook",
    "action": "partial",
    "symbol": "xht-usdt",
    "data": {
        "bids": [
            [0.1, 0.1],
            ...
        ],
        "asks": [
            [1, 1],
            ...
        ],
        "timestamp": "2020-12-15T06:45:27.766Z"
    },
    "time": 1608015328
}

trades


{
    "topic": "trade",
    "action": "partial",
    "symbol": "xht-usdt",
    "data": [
        {
            "size": 0.012,
            "price": 300,
            "side": "buy",
            "timestamp": "2020-12-15T07:25:28.887Z"
        },
        ...
    ],
    "time": 1608015328
}

Private Events
Connection


    client.on('open', () => {

        // Subscribe
        client.send(
            JSON.stringify({
                op: 'subscribe',
                args: ['order', 'wallet']
            })
        );

        // On message
        client.on('message', (data) => {
            console.log(JSON.parse(data));
        });

        // Unsubscribe
        client.send(
            JSON.stringify({
                op: 'unsubscribe',
                args: ['order', 'wallet']
            })
        );
    })

EVENTS
The private events you can subscribe to are:

Event	Description
order	Notifications for newly created orders and order updates.
wallet	Notifications for balance updates.
Private Updates
order


{
    "topic": "order",
    "action": "partial",
    "user_id": 1,
    "data": [
        {
            "id": "7d3d9545-b7e6-4e7f-84a0-a39efa4cb173",
            "side": "buy",
            "symbol": "xht-usdt",
            "type": "limit",
            "size": 0.1,
            "filled": 0,
            "price": 1,
            "stop": null,
            "status": "new",
            "fee": 0,
            "fee_coin": "xht",
            "meta": {},
            "fee_structure": {
                "maker": 0.1,
                "taker": 0.1
            },
            "created_at": "2020-11-30T07:45:43.819Z",
            "created_by": 1
        },
        ...
    ],
    "time": 1608022610
}

{
    "topic": "order",
    "action": "insert",
    "user_id": 1,
    "symbol": "xht-usdt",
    "data": [
        {
            "id": "7d3d9545-b7e6-4e7f-84a0-a39efa4cb173",
            "side": "buy",
            "symbol": "xht-usdt",
            "type": "limit",
            "size": 0.1,
            "filled": 0,
            "price": 1,
            "stop": null,
            "status": "new",
            "fee": 0,
            "fee_coin": "xht",
            "meta": {},
            "fee_structure": {
                "maker": 0.1,
                "taker": 0.1
            },
            "created_at": "2020-11-30T07:45:43.819Z",
            "updated_at": "2020-12-15T08:56:45.066Z",
            "created_by": 1
        },
        ...
    ],
    "time": 1608022610
}

{
    "topic": "order",
    "action": "insert",
    "user_id": 1,
    "symbol": "xht-usdt",
    "data": [
        {
            "id": "7d3d9545-b7e6-4e7f-84a0-a39efa4cb173",
            "side": "buy",
            "symbol": "xht-usdt",
            "type": "limit",
            "size": 0.1,
            "filled": 0,
            "price": 1,
            "stop": null,
            "status": "new",
            "fee": 0,
            "fee_coin": "xht",
            "meta": {},
            "fee_structure": {
                "maker": 0.1,
                "taker": 0.1
            },
            "created_at": "2020-11-30T07:45:43.819Z",
            "updated_at": "2020-12-15T08:56:45.066Z",
            "created_by": 1
        },
        ...
    ],
    "time": 1608022610
}

Order status and action
The status of the order can be new, pfilled, filled, and canceled.

The action of the data determines what caused it to happen. All three are explained below:

Action	Description
partial	All previous and current orders. Is the first order data received when connecting. Max: 50. Descending order.
insert	When user's order is added. The status of the order can be either new, pfilled, or filled.
update	When user's order status is updated. Status can be pfilled, filled, and canceled.
wallet


{
    "topic": "wallet",
    "action": "partial",
    "user_id": 1,
    "data": {
        "usdt_balance": 1,
        "usdt_available": 1,
        "xht_balance": 1,
        "xht_available": 1,
        "xmr_balance": 1,
        "xmr_available": 1,
        "btc_balance": 1,
        "btc_available": 1,
        "eth_balance": 1,
        "eth_available": 1,
        ...,
        "updated_at": "2020-12-15T08:41:24.048Z"
    },
    "time": 1608021684
}

Errors
List of http request errors you might get from HollaEx.
The HollaEx API uses the following error codes:

Error Code	Meaning
400	Bad Request -- Your request is invalid.
403	Unauthorized/Forbidden -- Your api token is not valid.
404	Not Found -- The specified request could not be found.
405	Method Not Allowed -- You tried to access a request with an invalid method.
410	Gone -- The request has been removed from our servers.
429	Too Many Requests -- You're requesting too many requests! Slow down!
500	Internal Server Error -- We had a problem with our server. Try again later.
503	Service Unavailable -- We're temporarily offline for maintenance. Please try again later.