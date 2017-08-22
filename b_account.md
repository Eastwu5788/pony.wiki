```
# 用户账号库
# create database b_account;

CREATE TABLE IF NOT EXISTS `user_account` (
	`id` int(11) unsigned NOT NULL AUTO_INCREMENT,
	`user_name` varchar(30) NOT NULL DEFAULT '' COMMENT '用户名',
	`mobile` char(15) NOT NULL DEFAULT '' COMMENT '手机号',
	`email` varchar(50) NOT NULL DEFAULT '' COMMENT '邮箱',
	`password` char(64) NOT NULL DEFAULT '' COMMENT '密码',
	`type` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '类型:0注册1微信2支付宝3微博4淘宝',
	`open_id` varchar(40) NOT NULL DEFAULT '' COMMENT '联合登录OPENID',
	`banned` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '禁用:0禁用1正常',
	`status` tinyint(2) unsigned NOT NULl DEFAULT '0' COMMENT '激活:0未激活 1激活',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY (`id`),
	KEY `idx_mobile` (`mobile`),
	KEY `idx_open_id` (`open_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='用户账号';

CREATE TABLE IF NOT EXISTS `user_info` (
	`id` int(11) unsigned NOT NULL AUTO_INCREMENT,
	`user_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '用户ID',
	`role_id` smallint(6) unsigned NOT NULL DEFAULT '0' COMMENT '角色ID',
	`nick_name` varchar(40) NOT NULL DEFAULT '' COMMENT '昵称',
	`gender` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '性别:0未知1男2女3其它',
	`avatar` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '头像',
	`status` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '状态:1有效 0无效',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY (`id`),
	KEY `idx_user_id` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='用户信息';

CREATE TABLE IF NOT EXISTS `user_access_token` (
	`id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
	`user_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '用户ID',
	`access_token` char(32) NOT NULL DEFAULT '' COMMENT '用户TOKEN',
	`salt` char(10) NOT NULL DEFAULT '' COMMENT '用户加密盐',
	`status` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '状态:1有效 0无效',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY(`id`),
	UNIQUE KEY `idx_access_token` (`access_token`),
	KEY `idx_user_id` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='用户登录token';

# 用户关注表
CREATE TABLE IF NOT EXISTS `user_follow` (
	`id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
	`user_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '用户ID',
	`follow_user` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '关注的用户ID',
	`status` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '状态1有效0无效',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY(`id`),
	KEY `idx_user_follow` (`user_id`, `follow_user`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='用户关注表';


ALTER TABLE `user_info` ADD COLUMN `ease_mob` varchar(32) NOT NULL DEFAULT '' COMMENT '环信' after `user_id`;
```