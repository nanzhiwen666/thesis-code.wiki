# H5 页面提供准入规则
## 目录
- 跨域资源共享（CORS）安全问题
- 本地数据库注入（Web Sql Injection）
- 本地存储风险（Local Storage and Session Storage）
- js多线程（Web Worker）风险
- Web Socket带来的嗅探风险
## 一、Ajax跨域资源共享（CORS）安全问题
&nbsp; &nbsp;&nbsp;防御：不要对Access–Control-Allow-Origin使用 *
## 二、本地存储安全问题
&nbsp; &nbsp;&nbsp;这里的本地存储主要指的是localstorage和sessionstorage。其他的比如windows.history，png cache等等不做讨论。
就如余弦说的，localstorage是大势所趋，因为随着网站的复杂性升级，cookie最多只能有4k，每个网站只能存放30或者50个cookie，这样大大制约了web的发展。所以localstorage和sessionstorage出现了（后面将不分开讨论）。

### 2.1 使用方式：
&nbsp; &nbsp;&nbsp;localstorage使用只能通过js去进行写入或者读取，存放格式为key-value格式，比如localStorage.set("key","value").这个意味着他没有cookie那么安全。

### 2.2 风险点：
&nbsp; &nbsp;&nbsp; js获取，因为是只能通过js设置和获取，导致的结果是不能像cookie一样设置httponly。所以可以配合CORS来获取网站的localstorage的信息。所以localstorage中不能存放敏感信息。
因为在各大主流的浏览器中，除了opera采用base64加密，其他都是采用明文存储的，所以在存储的时候最好在服务器端进行加密。
还有一个，可能会被植入广告追踪标志。
### 2.3 防御姿势：
&nbsp; &nbsp;&nbsp;不要存放敏感信息。
选择合适的域存放合适的信息，比如一次过期的信息就放在sessionstorage中。
对存放在其中的信息最好能够在服务端进行加密。
## 三、Web worker僵尸网络风险
H5中“解决”了js单线程问题，提出了web worker机制，它为js提供多线程支持，但是多线程带来了一个非常可怕的危险-僵尸网络。

### 3.1 使用方式：
```
var worker = new Worker("worker.js");
worker.postMessage("hello world");
worker.onmessage = function(){})
```
### 3.2 风险点：
&nbsp; &nbsp;&nbsp;风险点只有一个，那就是在用户不知情的情况下，使用pc端的资源往外发送大量的请求，如果受控的客户端（僵尸）够多，并且针对某一个目标发送，可以造成应用层的DDOS。（虽然是异域，但是不需要CORS配合，因为CORS只是限制客户端是否能够拿到服务器的数据，而不会限制发送这个事情）
其实这里还有一个`postMessage`的问题，放到API风险那个小结。

### 3.3 防御姿势：
&nbsp; &nbsp;&nbsp;不要访问不安全的站点
用户注意观察客户端资源占用情况，发现某个页面资源占用反常就关掉。
### 3.4 推荐姿势：
&nbsp; &nbsp;&nbsp;非常清晰，写一个webworker，然后注入到一些页面中去，只要访问这个页面，web worker就开始工作。



