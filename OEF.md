# 什么是OEF？
OEF是由OpenEmeraldFrp开发的一种语言，主要用Python开发。
# OEF的基础语法是什么？下面是对.oef文件的基础介绍
1.OEF是什么？<br>
OEF是适用于OpenEmeraldFrp官方推出的一种插件语法，目前官方文档已经写的很完整了<br>
2.尝试写一个OEF程序<br>
【1】首先进入OEF官方Github<br>
【2】下载OEF基础开发包<br>
【3】下载Python<br>
【4】定义OEF插件名称，简介，版本<br>
main{<br>
 plug_name:"官方OEF程序实例"<br>
 plug_text:"这是简介"<br>
 plug_version:"这是版本"<br>
}<br>
上方是一个实例<br>
【5】开发一个按钮<br>
让我们先来了解一下main，main作为在OEF语法中作为“后台运行项目”，意思是，程序各种非可视组件都在这里，maintrue是“前台运行程序”，各种可视组件都在这里<br>
例如：我想要做一个名为“快速配置内网穿透”的插件，并且有一个输入框和一个提交按钮<br>
main{              #后台运行项目<br>
 plug_name:"快速配置内网穿透"             #定义插件名称为“快速配置内网穿透”<br>
}<br>
maintrue{<br>
 main1.button{<br>
 main1.name:"提交"<br>
 main1.type:send          #设置按钮类型为提交<br>
 main1.type.url:example           #提交的地址，如果是非可视组件请填写type.main.名称<br>
 main1.send.main2<br>
}
 main2.input{<br>
 main2.put_text:"输入框默认文本"           #如果没有可以不填写<br>
 main.2.type:input<br>
 main2.type.send=main1.type.url               #得到地址<br>
}<br>
}<br>
【6】基础组件介绍<br>
main:<br>
plug_name 插件的名称<br>
plug_version 插件的版本<br>
plug_text 插件的简介<br>
maintrue:<br>
main.button 一个按钮<br>
main.button(size:20px) 一个大小为20px的按钮<br>
main.button(size:20px;color:red) 一个大小为20px的背景为红色的按钮
main.button(size:20px;color:red;textbackground-color:yello) 一个大小为20px的背景为红色文字为黄色的按钮<br>
main.input 一个输入框<br>