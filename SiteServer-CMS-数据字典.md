#### 1、文档说明

SiteServer CMS 5.0 数据字典将以MySQL数据库为准进行说明，SQLServer数据库数字字典除了字段数据类型外与MySQL一致。
数据库表分为三种类型：
+ 以bairong_开头：平台相关的表
+ 以siteserver_开头：站点相关的表
+ 以model_开头：存储内容的辅助表。

系统在不断进行更新的同时系统数据字典不能可能会有所变化，本文档也会实时更新，所以可能与您实际使用系统的数据字典可能存在不一致的情况。

#### 2、管理员表：bairong_Administrator

管理员表为bairong_Administrator，用于存储后台管理员账号

|ColumnName |Datatype|NULL|Definition|
|-|-|-|-| 
|UserName（主键）|NATIONAL VARCHAR(255)|NO|管理员用户名|
|Password|NATIONAL VARCHAR(255)|YES|密码|
|PasswordFormat|VARCHAR(50)|YES|密码格式：Clear（明文），Hashed（不可逆加密），Encrypted（可逆加密，默认）|
|PasswordSalt|NATIONAL VARCHAR(128)|YES|密钥|
|CreationDate|DATETIME|YES|创建时间|
|LastActivityDate|DATETIME|YES|最后一次登录时间|
|CountOfLogin|INT|YES|登录次数|
|CountOfFailedLogin|INT|YES|失败的登录次数，根据后台配置登录次数过多可能锁定此管理员|
|CreatorUserName|NATIONAL VARCHAR(255)|YES|创建管理员的管理员名称|
|IsLockedOut|VARCHAR(18)|YES|是否锁定|
|PublishmentSystemIdCollection|VARCHAR(50)|YES|拥有管理权限的站点ID集合，超级管理员本字段为空|
|PublishmentSystemId|INT|YES|最后一次管理的站点ID|
|DepartmentId|INT|YES|所属部门ID|
|AreaId|INT|YES|所属区域ID|
|DisplayName|NATIONAL VARCHAR(50)|YES|管理员姓名|
|Email|NATIONAL VARCHAR(50)|YES|管理员邮箱|
|Mobile|VARCHAR(20)|YES|管理员手机号码|

#### 3、栏目表：siteserver_Node

栏目表为siteserver_Node，用于存储站点下的栏目信息

|ColumnName |Datatype|NULL|Definition|
|-|-|-|-| 
|NodeId（主键）|INT|NO|自增长主键|
|NodeName|NATIONAL VARCHAR(255)|YES|栏目名称|
|NodeType|VARCHAR(50)|YES|栏目类型|
|PublishmentSystemId|INT|YES|站点ID|
|ContentModelId|VARCHAR(50)|YES|内容模型ID|
|ParentId|INT|YES|父节点ID|
|ParentsPath|NATIONAL VARCHAR(255)|YES|本栏目的所有父级栏目的ID号，以,分隔。如3,5,7指此栏目的上一级ChannelID为7，上两级ChannelID为5，上三级ChannelID为3|
|ParentsCount|INT|YES|此栏目在所有父级栏目的数目，值为3指有三个父级栏目|
|ChildrenCount|INT|YES|指此栏目所有的子栏目的数目|
|IsLastNode|VARCHAR(18)|YES|是否是栏目数的最后一个节点|
|NodeIndexName|NATIONAL VARCHAR(255)|YES|栏目索引，栏目的唯一标识，可以为空|
|NodeGroupNameCollection|NATIONAL VARCHAR(255)|YES|栏目组，多个栏目组以,分割|
|Taxis|INT|YES|排序|
|AddDate|DATETIME|YES|添加时间|
|ImageUrl|VARCHAR(200)|YES|图片路径|
|Content|LONGTEXT|YES|栏目内容属性|
|ContentNum|INT|YES|本栏目下的内容数量|
|FilePath|VARCHAR(200)|YES|栏目生成路径|
|ChannelFilePathRule|VARCHAR(200)|YES|下级栏目生成路径的规则|
|ContentFilePathRule|VARCHAR(200)|YES|内容生成路径的规则|
|LinkUrl|VARCHAR(200)|YES|栏目外部链接|
|LinkType|VARCHAR(200)|YES|栏目链接类型|
|ChannelTemplateId|INT|YES|栏目模板Id|
|ContentTemplateId|INT|YES|内容模板Id|
|Keywords|NATIONAL VARCHAR(255)|YES|关键字列表|
|Description|NATIONAL VARCHAR(255)|YES|页面描述|
|ExtendValues|LONGTEXT|YES|存储栏目其他属性|

#### 4、站点表：siteserver_PublishmentSystem

站点表为siteserver_PublishmentSystem，用于存储系统内的站点信息

|ColumnName |Datatype|NULL|Definition|
|-|-|-|-| 
|PublishmentSystemId（主键）|INT|NO|主键，与siteserver_Node表的NodeId一致|
|PublishmentSystemName|NATIONAL VARCHAR(50)|YES|站点名称|
|PublishmentSystemType|VARCHAR(50)|YES|站点类型，包含CMS与WCM|
|AuxiliaryTableForContent|VARCHAR(50)|YES|内容辅助表|
|AuxiliaryTableForGovPublic|VARCHAR(50)|YES|信息公开辅助表|
|AuxiliaryTableForGovInteract|VARCHAR(50)|YES|互动交流辅助表|
|AuxiliaryTableForVote|VARCHAR(50)|YES|投票辅助表|
|AuxiliaryTableForJob|VARCHAR(50)|YES|招聘辅助表|
|IsCheckContentUseLevel|VARCHAR(18)|YES|是否使用多级审核|
|CheckContentLevel|INT|YES|多级审核次数|
|PublishmentSystemDir|VARCHAR(50)|YES|站点文件夹名称（主站时为null）|
|PublishmentSystemUrl|VARCHAR(200)|YES|发布系统域名（站点路径）|
|IsHeadquarters|VARCHAR(18)|YES|是否是主站|
|ParentPublishmentSystemId|INT|YES|上级站点ID|
|Taxis	INT|YES|排序|
|SettingsXml|LONGTEXT|YES|其他站点配置|

#### 5、内容表：model_Content

内容表为model_Content，用于存储系统内的内容信息。这是系统默认的内容辅助表，也可以自定义辅助表。

|ColumnName |Datatype|NULL|Definition|
|-|-|-|-| 
|ID（主键）|INT|NO|内容ID，自增长主键|
|NodeID|INT|YES|栏目ID|
|PublishmentSystemID|INT|YES|站点ID|
|AddUserName|NVARCHAR(255)|YES|添加内容管理员|
|LastEditUserName|NVARCHAR(255)|YES|最后编辑内容管理员|
|WritingUserName|NVARCHAR(255)|YES|前台用户帐号（如果本内容是投稿的话）|
|LastEditDate|DATETIME|YES|最后编辑时间|
|Taxis|INT|YES|内容排序|
|ContentGroupNameCollection|NVARCHAR(255)|YES|内容所属内容组|
|Tags|NVARCHAR(255)|YES |内容标签|
|SourceID|INT|YES|复制内容ID（如果本内容是复制的话）|
|ReferenceID|INT|YES|引用内容ID（如果本内容是引用的话）|
|IsChecked|VARCHAR(18)|YES|是否审核通过|
|CheckedLevel|INT|YES|当前审核级别|
|Comments|INT|YES|内容评论总数|
|Photos|INT|YES|图片数量（如果本内容是图片模型的话）|
|Hits|INT|YES|文章总点击量|
|HitsByDay|INT|YES|最近一天点击量|
|HitsByWeek|INT|YES|最近一周点击量|
|HitsByMonth|INT|YES|最近一月点击量|
|LastHitsDate|DATETIME|YES|最后点击时间|
|SettingsXML|LONGTEXT |YES|虚拟字段数据存储|
|Title|NVARCHAR(255)|YES|内容标题|
|SubTitle|NVARCHAR(255)|YES|副标题|
|ImageUrl|VARCHAR(200)|YES|图片|
|VideoUrl|VARCHAR(200)|YES|视频|
|FileUrl|VARCHAR(200)|YES|附件|
|LinkUrl|VARCHAR(200)|YES|外部链接|
|Content|LONGTEXT|YES|内容|
|Summary|LONGTEXT|YES|内容摘要|
|Author|NVARCHAR(255)|YES|作者|
|Source|NVARCHAR(255)|YES |来源|
|IsRecommend|VARCHAR(18) |YES|是否推荐|
|IsHot|VARCHAR(18)|YES|是否热点|
|IsColor|VARCHAR(18)|YES|是否醒目|
|IsTop|VARCHAR(18)|YES|是否置顶
|AddDate|DATETIME|YES|添加日期|

#### 6、用户表：bairong_Users

用户表为bairong_Users，用于存储系统内的用户信息。

|ColumnName |Datatype|NULL|Definition|
|-|-|-|-| 
|UserId（主键）|INT|NO|用户ID，自增长主键|
|UserName|NVARCHAR(255)|YES|用户名|
|Password|NVARCHAR(255)|YES|密码|
|PasswordFormat|VARCHAR(50)|YES|加密方式|
|PasswordSalt|NVARCHAR(128)|YES|密钥|
|GroupId|INT|YES|所属用户组ID|
|CreateDate|DATETIME|YES|注册时间|
|LastResetPasswordDate|DATETIME|YES|最新重置密码时间|
|LastActivityDate|DATETIME|YES|最新活动时间|
|CountOfLogin|INT|YES|登录次数|
|CountOfFailedLogin|INT|YES|登录失败次数|
|CountOfWriting|INT|YES|投稿数量|
|IsChecked|VARCHAR(18)|YES|是否审核通过|
|IsLockedOut|VARCHAR(18)|YES|是否锁定帐号|
|DisplayName|NVARCHAR(255)|YES|昵称|
|Email|NVARCHAR(255)|YES|邮箱|
|Mobile|VARCHAR(20)|YES|手机|
|AvatarUrl|VARCHAR(200)|YES|头像|
|Organization|NVARCHAR(255)|YES |所在单位|
|Department|NVARCHAR(255)|YES|所在部门|
|Position|NVARCHAR(255)|YES|职位|
|Gender	VARCHAR(50)|YES|性别|
|Birthday|VARCHAR(50)|YES|生日|
|Education|NVARCHAR(255)|YES|教育程度|
|Graduation|NVARCHAR(255)|YES|毕业院校|
|Address|NVARCHAR(255)|YES|地址|
|Interests|NVARCHAR(255)|YES|兴趣爱好|
|Signature|NVARCHAR(200)|YES|个性签名|
|ExtendValues|LONGTEXT|YES|扩展字段数据存储|
