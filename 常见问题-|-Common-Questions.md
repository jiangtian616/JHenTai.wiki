Q1：为什么我的画廊列表里没有画廊标签？感觉列表很空旷。
![image](https://user-images.githubusercontent.com/43414462/212447845-83a63a5f-4da4-4027-aa9e-c20f746b6b0c.png)

A1：在E站官网把列表样式修改为有标签的，如果你E站自己列表没有标签，JHenTai当然也解析不到标签。
![image](https://user-images.githubusercontent.com/43414462/212447897-5a53b54d-d38f-4d41-aa3a-5ac0b6a4903d.png)

<br/><br/>

Q2：我不想修改网页上的列表样式，我想网页端用一个样式，JHenTai里用另一个样式。

A2：食不食油饼？解决思路是网页端和JHenTai用不同的Profile（不知道Profile是什么的自己看[官网设置页面](https://e-hentai.org/uconfig.php)）。JHenTai`设置`-`EH`里勾选上`使用单独的Profile`，会自动在E站创建一个名称为JHenTai的Profile，并优先使用。

PS：强烈不推荐使用额外的Profile，JHenTai最早就没考虑过自定义Profile，很反我的设计理念。此外，像FEhViewer、EHPanda等其他应用默认会直接创建各自的Profile，而普通用户的Profile数量是有上限的，这种情况下创建新的Profile会直接失败。

<br/><br/>

Q3：为什么选择里站后无法加载画廊，提示Sad Panda无响应数据。

A3：先尝试更换梯子节点看是否能解决。如果你是使用账号密码登陆的话，请注销后复制你网页上的Cookie重新用Cookie登录一次。

<br/><br/>

Q4：如何导入or导出各种数据？

A4：配置文件都存储在安装目录下的，根据不同平台，复制配置文件后直接丢到相应的应用目录下就行。
![image](https://user-images.githubusercontent.com/43414462/212448636-6ff8d868-aac4-4ce3-82db-6348ad079a2b.png)

<br/><br/>

Q5：如何恢复我的下载记录？

A5：确保你的画廊文件夹在对应的下载路径中，每个画廊文件夹里会有一个`.metadata`文件储存着下载元信息。点击`设置`-`下载`-`恢复下载记录`中即可恢复。


