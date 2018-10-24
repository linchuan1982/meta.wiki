# 开放平台接入示例

## 1. social和publish增加对应的代码

参考秒拍和梨视频 

## 2. setting.py增加INSTALLED_APPS

`'social.provider.***'`

## 3. 数据库中增加Social相关项（admin界面操作）
`Social application groups` 和 `Social applications`  
**特别注意：social application中publish_fields如果没有值应该初始化为空字典{}**  

## 4. 数据库中增加Partner相关项
_**注意关联对应的social.provider**_  
update:现在可以在admin页面进行修改

## 5. 对应用户的特殊要求应当publish.provider下处理
