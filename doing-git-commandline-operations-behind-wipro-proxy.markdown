Written by Jayabroto Das @bdrejayabroto

Git proxy needs to be set when working with Gitlab within Wipro network. Open "git-proxy-on.bat" and replace $user and $password with your Wipro network user and password. Then run the file.

Once outside of Wipro network Git proxy needs to be disabled. Run "git-proxy-off.bat".

In case of doubt run following 2 commands to verify Git proxy settings: "git config --get https.proxy" "git config --get http.proxy".

I found that a proxy server is running in Wipro network at proxy1.wipro.com on 8080 port for https and http connections. It should work across Wipro network.git-proxy-off.bat git-proxy-on.bat

[git-proxy-on.bat](https://gitlab.com/bdre/documentation/uploads/1cf1f4ff39d699d461ded084890b9516/git-proxy-on.bat)
[git-proxy-off.bat](https://gitlab.com/bdre/documentation/uploads/2bd0cc8d0d5efab94fc5f8863038b716/git-proxy-off.bat)

[How to run Maven behind proxy?](http://maven.apache.org/guides/mini/guide-proxies.html)