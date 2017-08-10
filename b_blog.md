```
# 用户博客库
# create database b_blog;

# 博客文章类别表
CREATE TABLE IF NOT EXISTS `blog_kind` (
	`id` int(11) unsigned NOT NULL AUTO_INCREMENT,
	`user_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '分类所属用户ID',
	`title` varchar(50) NOT NULL DEFAULT '' COMMENT '分类标题',
	`status` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '状态:1有效 0无效',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY(`id`),
	KEY `idx_user_id` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='博客分类';

# 用户博客文章表
CREATE TABLE IF NOT EXISTS `blog_article` (
	`id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
	`user_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '作者ID',
	`kind_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '类别ID',
	`title` varchar(100) NOT NULL DEFAULT '' COMMENT '文章标题',
	`content` varchar(8000) NOT NULL DEFAULT '' COMMENT '文章内容',
	`status` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '状态:1公开 2编辑中 3私有 10删除',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY(`id`),
	KEY `idx_user_id` (`user_id`, `status`),
	KEY `idx_kind_id` (`kind_id`, `status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='博客文章';

# 用户评论表
CREATE TABLE IF NOT EXISTS `blog_comment` (
	`id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
	`share_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '动态文章ID',
	`user_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '评论用户ID',
	`reply_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '回复的评论ID',
	`content` varchar(250) NOT NULL DEFAULT '' COMMENT '评论内容',
	`status` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '状态:1公开 0删除',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY(`id`),
	KEY `idx_share_user` (`share_id`, `user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='博客文章评论';

# 用户评论点赞表
CREATE TABLE IF NOT EXISTS `comment_like` (
	`id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
	`comment_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '评论ID',
	`user_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '点赞用户ID',
	`status` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '状态1有效0无效',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY(`id`),
	KEY `idx_comment_user` (`comment_id`, `user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='评论点赞表';

# 用户点赞表
CREATE TABLE IF NOT EXISTS `blog_like` (
	`id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
	`share_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '用户动态文章ID',
	`user_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '点赞用户ID',
	`status` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '状态:1有效 0无效',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY(`id`),
	KEY `idx_share_user` (`share_id`, `user_id`),
	KEY `idx_user_status` (`user_id`, `status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='用户点赞表';

CREATE TABLE IF NOT EXISTS `blog_article_meta` (
	`id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
	`share_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '动态ID',
	`user_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '用户ID',
	`hit` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '访问量',
	`like` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '点赞量',
	`comment` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '评论量',
	`status` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '状态:1有效 0无效',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY(`id`),
	KEY `idx_share_id` (`share_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='文章附表'; 

# 图片表（项目所有图片存储）
CREATE TABLE IF NOT EXISTS `image` (
	`id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
	`share_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '动态ID',
	`user_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '上传用户ID',
	`image_o` varchar(100) NOT NULL DEFAULT '' COMMENT '原图地址',
	`image_a` varchar(100) NOT NULL DEFAULT '' COMMENT '缩略图a地址',
	`image_width` smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT '宽',
	`image_height` smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT '高',
	`file_name` varchar(32) NOT NULL DEFAULT '' COMMENT '文件名',
	`file_ext` varchar(10) NOT NULL DEFAULT '' COMMENT '后缀',
	`mime_type` varchar(20) NOT NULL DEFAULT '' COMMENT '媒体类型',
	`file_size` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '文件大小',
	`hash_key` varchar(32) NOT NULL DEFAULT '' COMMENT 'hash',
 	`status` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '状态:1有效 0无效',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY(`id`),
	KEY `idx_share_id` (`share_id`),
	KEY `idx_hash_key` (`hash_key`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='图片';

# 视频表（项目所有视频存储）
CREATE TABLE IF NOT EXISTS `video` (
	`id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
	`share_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '视频对应动态ID',
	`video_url` varchar(100) NOT NULL DEFAULT '' COMMENT '视频地址',
	`video_width` smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT '宽度',
	`video_height` smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT '高度',
	`screen_shot` varchar(100) NOT NULL DEFAULT '' COMMENT '截图地址',
	`playing_time` smallint(4) unsigned NOT NULL DEFAULT '0' COMMENT '视频播放时长',
	`file_name` varchar(32) NOT NULL DEFAULT '' COMMENT '文件名',
	`file_size` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '文件大小',
	`file_ext` varchar(10) NOT NULL DEFAULT '' COMMENT '后缀',
	`mime_type` varchar(20) NOT NULL DEFAULT '' COMMENT '媒体类型',
	`hash_key` varchar(32) NOT NULL DEFAULT '' COMMENT 'hash',
	`bitrate_mode` varchar(32) NOT NULL DEFAULT '' COMMENT '比特率',
	`status` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '状态:1有效 0无效',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY(`id`),
	KEY `idx_share_id` (`share_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='视频';

# 首页文章推荐表
CREATE TABLE IF NOT EXISTS `home_recommend` (
	`id` int(11) unsigned NOT NULL AUTO_INCREMENT,
	`share_id` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '推荐的文章ID',
	`reco_cover` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '推荐文章封面',
	`reco_intro` varchar(350) NOT NULL DEFAULT '' COMMENT '推荐描述',
	`weight` tinyint(3) unsigned NOT NULL DEFAULT '0' COMMENT '推荐权重',
	`operator_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '审核人员ID',
	`status` tinyint(2) unsigned NOT NULL DEFAULT '0' COMMENT '状态:1推荐中0删除2审核中3审核不通过',
	`created_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
	`updated_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
	PRIMARY KEY(`id`),
	KEY `idx_share_id` (`share_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='首页推荐表';

# 追加用户评论的回复
ALTER TABLE `blog_comment` ADD COLUMN `reply_user_id` int(11) unsigned NOT NULL DEFAULT '0' COMMENT '回复用户ID' after `reply_id`;
```